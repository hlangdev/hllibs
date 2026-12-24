.PHONY: all build cli test bench clean

HLC ?= hlc
HLC_CPU ?= auto

all: build

build:
	mkdir -p build
	cpu="$(HLC_CPU)"; if [ "$$cpu" = "auto" ]; then case "$$(uname -m)" in x86_64|amd64) cpu="x86-64-v3";; *) cpu="";; esac; fi; \
	if [ -n "$$cpu" ]; then $(HLC) build -c -O3 --cpu "$$cpu" -o build/hltensor.o; else $(HLC) build -c -O3 -o build/hltensor.o; fi

cli:
	mkdir -p build/cli
	ln -sfn ../../src build/cli/src
	printf '[package]\nname = "hltensor_cli"\nversion = "0.3.0"\n\n[build]\nentry = "src/main.hln"\nopt = 3\n\n[dependencies]\nhlgpu = "../../../hlgpu"\n' > build/cli/h.toml
	cpu="$(HLC_CPU)"; if [ "$$cpu" = "auto" ]; then case "$$(uname -m)" in x86_64|amd64) cpu="x86-64-v3";; *) cpu="";; esac; fi; \
	if [ -n "$$cpu" ]; then $(HLC) build build/cli -O3 --cpu "$$cpu" -o build/hltensor; else $(HLC) build build/cli -O3 -o build/hltensor; fi

test:
	cpu="$(HLC_CPU)"; if [ "$$cpu" = "auto" ]; then case "$$(uname -m)" in x86_64|amd64) cpu="x86-64-v3";; *) cpu="";; esac; fi; \
	if [ -n "$$cpu" ]; then $(HLC) test --cpu "$$cpu" tests/; else $(HLC) test tests/; fi

bench: cli
	./build/hltensor bench

clean:
	rm -rf build
