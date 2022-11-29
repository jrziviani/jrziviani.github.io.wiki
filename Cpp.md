* Disable method in compile time with **C++17**
```C++
std::vector<std::string> errors_;
std::stringstream stringstr_;

#if enable-test==ON
        constexpr static bool use_vector = true;
#else
        constexpr static bool use_vector = false;
#endif

public:
    mock_error()
    {
    }

    template <typename T = std::string>
    std::enable_if_t<use_vector, T> get_last_error_msg()
    {
        if (errors_.size() == 0) {
            return "";
        }

        return errors_.back();
    }

    template <typename T = std::string>
    std::enable_if_t<use_vector, T> get_first_error_msg()
    {
        if (errors_.size() == 0) {
            return "";
        }

        return errors_[0];
    }

    template <typename T = std::string>
    std::enable_if_t<use_vector, T> get_error_msg(size_t index)
    {
        if (errors_.size() <= index) {
            return "";
        }

        return errors_[index];
    }

    template <typename T = void>
    std::enable_if_t<use_vector, T> clear()
    {
        errors_.clear();
    }
```