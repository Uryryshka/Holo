#include <algorithm>
#include <chrono>
#include <cstdint>
#include <iostream>
#include <mutex>
#include <string>
#include <unordered_map>

using Clock = std::chrono::steady_clock;

class TokenBucketRateLimiter {
public:
    TokenBucketRateLimiter(double capacity, double refill_per_sec)
        : capacity_(capacity), refill_per_sec_(refill_per_sec) {
        if (capacity_ <= 0.0 || refill_per_sec_ <= 0.0) {
            throw std::invalid_argument("Capacity and refill rate must be positive");
        }
    }

    // Возвращает true, если запрос разрешён, и списывает `tokens` (по умолчанию 1).
    bool Allow(const std::string& client_id, double tokens = 1.0,
               Clock::time_point now = Clock::now()) {
        if (tokens <= 0.0) {
            return true;
        }

        std::lock_guard<std::mutex> lock(mutex_);
        auto& bucket = buckets_[client_id];

        if (!bucket.initialized) {
            bucket.tokens = capacity_;
            bucket.last_update = now;
            bucket.initialized = true;
        } else if (now > bucket.last_update) {
            const double elapsed_sec =
                std::chrono::duration<double>(now - bucket.last_update).count();
            bucket.tokens = std::min(capacity_, bucket.tokens + elapsed_sec * refill_per_sec_);
            bucket.last_update = now;
        }

        if (bucket.tokens >= tokens) {
            bucket.tokens -= tokens;
            return true;
        }

        return false;
    }

private:
    struct BucketState {
        double tokens = 0.0;
        Clock::time_point last_update{};
        bool initialized = false;
    };

    const double capacity_;
    const double refill_per_sec_;
    std::mutex mutex_;
    std::unordered_map<std::string, BucketState> buckets_;
};

int main() {
    // Лимит: до 5 запросов в пике, пополнение со скоростью 2 запроса/сек.
    TokenBucketRateLimiter limiter(5.0, 2.0);
    auto t0 = Clock::now();

    for (int i = 1; i <= 7; ++i) {
        bool allowed = limiter.Allow("user_42", 1.0, t0);
        std::cout << "Burst request #" << i << ": "
                  << (allowed ? "ALLOWED" : "RATE_LIMITED") << "\n";
    }

    // Сдвигаем время на 1 секунду вперёд -> должно добавиться ~2 токена.
    auto t1 = t0 + std::chrono::seconds(1);
    std::cout << "After 1s: "
              << (limiter.Allow("user_42", 1.0, t1) ? "ALLOWED" : "RATE_LIMITED") << "\n";

    return 0;
}
