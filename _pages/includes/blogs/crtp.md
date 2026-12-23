---
permalink: /blogs/crtp
title: "Static Polymorphism: CRTP & Concepts"
excerpt: ""
author_profile: false
---

Earlier on I came across what is the difference between **CRTP**(Curiously Recurring Template Pattern) and C++20 **Concepts** when it comes to static polymorphism. My original impression of these 2 techniques are that: CRTP is ***THE*** mechansim that enables static polymorphism while Concepts help to place constraints on template. However, as I research and learn more on this topic, I realize my understanding is only partial. Hence this blog aims to write down my newest understanding.

## CRTP for Static Polymorphism

Firstly a reminder for why in HFT world we need static polymorphism: runtime polymorphism introduces virtual function dispatch, which can make inlining and other compiler optimizations more difficult. When we know all the concrete types at compile time, no need to pay for virtual dispatch.

CRTP is an inheritance technique to achieve such static polymorphism by having the base class downcasts to derived class and resolve to the derived class's implementation at compile time.

The following is a very simple illustrations:
```cpp
template<typename Derived>
class InstrumentedStrategy {
public:
    void on_market_data(const Event& event) {
        auto start = read_tsc();
        static_cast<Derived&>(*this).process_impl(event);
        auto end = read_tsc();
        record_latency(end - start);
    };
};

class MomentumStrategy: public InstrumentedStrategy<MomentumStrategy> {
public:
    void process_impl(const Event& event) {
        // Momentum-specific processing
    }
};

class MeanReversionStrategy: public InstrumentedStrategy<MeanReversionStrategy> {
public:
    void process_impl(const Event& event) {
        // Mean-reversion-specific processing
    }
};
```

Each concrete Strategy only needs to provide `process_impl` and its inheritance nature from `InstrumentedStrategy` base class gives it the latency-recording functionality. 

This is one of the key characteristics of CRTP: it combines reusable base-class functionality with compile-time dispatch to the derived class.

## Concepts for Compile-Time Constraints

Do we necessarily need **CRTP** to achieve static polymorphism? The answer is no. C++ already provides template as a powerful mechansim to achieve so.

```cpp
template<typename Strategy>
class TradeEngine {
public:
    TradeEngine(Strategy& strategy): s(strategy) {}
    void on_market_data(const Event& e) {
        s.process_impl(e);
    }

private:
    Strategy& s;
};

class MomentumStrategy {
public:
    void process_impl(const Event& event) {
        // Momentum-specific processing
    }
};

class MeanReversionStrategy {
public:
    void process_impl(const Event& event) {
        // Mean-reversion-specific processing
    }
};

TradeEngine<MomentumStrategy> momentum_engine;
TradeEngine<MeanReversionStrategy> mean_reversion_engine;
```

We can see here the template-based implementation does not need inheritance-based CRTP, has no virtual function dispatch and compiler knows the concrete strategy type at compile time. So this is already static polymorphism.

The only missing piece might be, there is an implicit assumption that the type passed into the `TradeEngine` must implement the function `process_impl`. If this is prior to C++20, we might have to utilize `std::enable_if_t` to trigger **SFINAE** to enforce the constraint requirement.. However, since C++20 we could directly utilize concepts to achieve the goal in a concise manner.

```cpp
#include <concepts>

template<typename Strategy>
concept StrategyConcept = requires(Strategy& t, const Event& e) {
    {t.process_impl(e)} -> std::same_as<void>;
};

template<StrategyConcept Strategy>
class TradeEngine { ... };
```

Now the constraint is explicit. For any type to instantiate a `TradeEngine` it needs to have implemented the `process_impl` interface. Concepts therefore complement the existing template-based static polymorphism by making its requirements explicit and easier to reason about.

## CRTP vs Concepts

If template with Concepts could already achieve static polymorphism, what exactly does CRTP bring to the table?

In the CRTP example, `InstrumentedStrategy` provides a reusable `on_market_data()` implementation for measuring the latency, while the derived class supplies the strategy-specific part through `process_impl`.

In the Concepts example, the concept specifies the requirements a type must satisfy to be used as the template argument for `TradeEngine`. In this case, the type must support calling `process_impl()` with an `Event` argument and return `void`.

In a nutshell, CRTP is about providing and reusing behavaior through inheritance, whereas Concepts are about specifying compile-time constraints on types. They solve different problems and are therefore not competing techniques.

## Combining CRTP and Concepts

The main point to make here is, we can actually combining CRTP with Concepts together: Concepts make the CRTP contract explicit.

For example, we can polish the earlier code example as follows:

```cpp
template<typename T>
concept Strategy = requires(T& strategy, const Event& event) {
    { strategy.process_impl(event) } -> std::same_as<void>;
};

template<typename Derived>
class InstrumentedStrategy {
public:
    void on_market_data(const Event& event) requires Strategy<Derived> { // 1
        ...
    };
};

// Concrete strategy implementation ...

static_assert(Strategy<MomentumStrategy>); // 2
```

There is one caveat worth mentioning: we cannot directly constrain the CRTP base with `template<Strategy Derived>`, because when `InstrumentedStrategy<MomentumStrategy>` is instantiated as a base class, `MomentumStrategy` is still an incomplete type. 

The typical workaround is to either as `// 1` to put the constraint on the specific member function, or `// 2` place a static assert after the detail type implementation.

## Conclusion

Ultimately, CRTP and Concepts are not competing mechanisms for static polymorphism. They serve different purposes, and understanding their distinctions helps us choose the right abstractions when designing generic C++ code.

+ Use **Concepts** when you want to specify what operations a type must support without imposing an inheritance relationship. This is particularly useful when designing generic algorithms or interfaces that should work with unrelated types.

+ Use **CRTP** when you want to provide reusable functionality through a base class while allowing derived classes to customize selected operations through compile-time dispatch. It is particularly useful when multiple types share common behavior but need their own implementations of certain operations.

And when both requirements exist, there is no reason not to combine them: use **CRTP** for behavior reuse and Concepts to make the requirements explicit.