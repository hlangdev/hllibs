HLC ?= hlc
HVC ?= hvc

BUILD_DIR := build
PRISM := $(BUILD_DIR)/prism
WORKER := $(BUILD_DIR)/prism_worker

.PHONY: all compile worker test clean

all: compile

$(BUILD_DIR):
	@mkdir -p $(BUILD_DIR)

compile: $(PRISM)

$(PRISM): src/*.hln h.toml | $(BUILD_DIR)
	$(HLC) build -O2 -I src -o $(PRISM)

worker: $(WORKER)

$(WORKER): src/prism_worker.hlv | $(BUILD_DIR)
	$(HVC) build src/prism_worker.hlv -O2 -o $(WORKER)

test: | $(BUILD_DIR)
	$(HLC) test -I src tests/hl_prism_test.hln

clean:
	rm -rf $(BUILD_DIR) prism.html prism.svg prism.json
