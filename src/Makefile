CXX      ?= g++
CXXFLAGS ?= -ggdb3 -std=c++11 -Wall -Wpedantic -DDEBUG=1
LDFLAGS  ?= -ggdb3
BUILD    := BUILD
THIRD    := ../third_party

INCLUDES := -I. -I$(THIRD)/libproperty/src -I$(THIRD)/o2logger/src
STLIBS   := $(THIRD)/libproperty/src/BUILD/libproperty.a \
            $(THIRD)/o2logger/src/BUILD/libo2logger.a

SRCS := main.cpp utils.cpp server.cpp engine.cpp select.cpp poll.cpp \
        poll_async.cpp epoll.cpp http.cpp client.cpp proxy_client.cpp
OBJS := $(patsubst %.cpp,$(BUILD)/%.o,$(SRCS))

all: $(BUILD)/o2proxy

$(BUILD)/o2proxy: $(OBJS) $(STLIBS)
	$(CXX) $(LDFLAGS) -o $@ $(OBJS) $(STLIBS) -lpthread

$(BUILD)/%.o: %.cpp | $(BUILD)
	$(CXX) $(CXXFLAGS) $(INCLUDES) -c $< -o $@

$(BUILD):
	mkdir -p $(BUILD)

clean:
	rm -rf $(BUILD)

.PHONY: all clean
