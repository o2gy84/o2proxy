CXX      ?= g++
CXXFLAGS ?= -ggdb -std=c++11 -Wall -Wpedantic
BUILD    := BUILD

SRCS := logger.cpp
OBJS := $(patsubst %.cpp,$(BUILD)/%.o,$(SRCS))

all: $(BUILD)/libo2logger.a

$(BUILD)/libo2logger.a: $(OBJS)
	ar rcs $@ $^

$(BUILD)/%.o: %.cpp | $(BUILD)
	$(CXX) $(CXXFLAGS) -c $< -o $@

$(BUILD):
	mkdir -p $(BUILD)

clean:
	rm -rf $(BUILD)

.PHONY: all clean
