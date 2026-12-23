CXXFLAGS := -std=c++20 -Wall -Wextra -Wpedantic
# Command Line Tools 16.2 crash with AddressSanitizer on macOS 27.
# After updating them, change this to: address,undefined (then run make clean)
SAN := undefined
SRCS := $(wildcard src/*.cpp)
HDRS := $(wildcard src/*.hpp src/*.h)

build/redis: $(SRCS) $(HDRS)
	@mkdir -p build
	$(CXX) $(CXXFLAGS) -g -fsanitize=$(SAN) $(SRCS) -o $@

build/redis-bench: $(SRCS) $(HDRS)
	@mkdir -p build
	$(CXX) $(CXXFLAGS) -O2 $(SRCS) -o $@

.PHONY: run bench clean
run: build/redis
	./build/redis

bench: build/redis-bench
	./build/redis-bench

clean:
	rm -rf build
