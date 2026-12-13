CXX      ?= g++
CXXFLAGS ?= -ggdb -std=c++11 -Wall -Wpedantic
BUILD    := BUILD

SRCS := options.cpp config.cpp utils.cpp settings.cpp settings_storage.cpp
OBJS := $(patsubst %.cpp,$(BUILD)/%.o,$(SRCS))

all: $(BUILD)/libproperty.a

$(BUILD)/libproperty.a: $(OBJS)
	ar rcs $@ $^

$(BUILD)/%.o: %.cpp | $(BUILD)
	$(CXX) $(CXXFLAGS) -c $< -o $@

$(BUILD):
	mkdir -p $(BUILD)

clean:
	rm -rf $(BUILD)

.PHONY: all clean
