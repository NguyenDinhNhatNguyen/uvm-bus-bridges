# uvm-bus-bridges

UVM testbenches for bus protocol blocks: AHB-Lite to APB bridge, APB to Wishbone bridge and an AXI4-Lite register file.

Part of [UVM-IP-Verification](https://github.com/NguyenDinhNhatNguyen/UVM-IP-Verification), split by topic. Same testbench style, scripts and license as the rest of the set.

Author: Nguyen Dinh Nhat Nguyen

UVM testbenches for small open-source IP blocks. Every testbench checks data with a reference and an actual path, prints clear `STIMULUS`, `EXPECTED`, `ACTUAL`, `MATCHED` or `MISMATCHED` lines, and has a bug-injection run that proves the testbench can fail.

| IP | Description | Status |
|---|---|---|
| [axil_regfile](axil_regfile) | AXI4-Lite slave register file (3 RW registers, read-only ID, byte strobes, SLVERR), own RTL, five-channel master model, two bug-injection runs | Done |
| [apb2wb](apb2wb) | APB to Wishbone classic bridge (wait states, 16 clock timeout, PSLVERR), own RTL, Wishbone slave model with planned delays, two bug-injection runs | Done |
| [ahb2apb](ahb2apb) | AHB-Lite to APB bridge (single 32 bit transfers, APB wait states, two cycle ERROR response), own RTL, AHB master and APB slave models, cycle accurate model, two bug-injection runs | Done |

## Tools

Tested with Questa 10.2c (local, UVM 1.1d): all IPs, with `./run_all.sh` giving 87 of 87 lines OK in the original repository before the split. Not rerun after the split. Questa 2021.2 was used for UART and SPI only. Not tested with other simulators.

## Run

All IPs in one command (normal runs and bug-injection runs, prints a table):

```
./run_all.sh              # about 10 to 15 minutes with Questa
./run_all.sh ahb2apb  # only the IPs named
NSEED=5 ./run_all.sh      # 5 random seeds per normal test, seeds printed; a failing seed is rerun with WAVE=1 into logs/
```

Each IP has a script that needs no `make`:

```
cd <ip>/sim
./run_questa.sh <test_name>             # random seed
SEED=1 ./run_questa.sh <test_name>      # fixed seed
BUG=1 ./run_questa.sh <test_name>       # DUT with a deliberate bug, expects UVM_ERROR
WAVE=1 SEED=1 ./run_questa.sh <test_name>  # also logs all signals to vsim.wlf
```

The course-style `Makefile` is also kept: `source env.sh; cd sim; make compile_<ip>; make run test_name=<test_name>`.

Sample logs are in `<ip>/results/`. Each test prints `[CHECKPOINT] n. <step> ... PASS/FAIL` at the end of every phase, so a failing run shows in the log which phase went wrong.

## License

MIT for the testbench code and the RTL written for this repository, see [LICENSE](LICENSE). The third-party DUTs keep their own licenses, see [LICENSE-NOTES.md](LICENSE-NOTES.md).
