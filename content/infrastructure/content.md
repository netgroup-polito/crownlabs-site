+++
fragment = "content"
#disabled = true
date = "2026-12-28"
weight = 100
#background = ""
#title = "Infrastructure"
#subtitle = ""
+++

## Infrastructure

CrownLabs runs on 12 physical servers hosted at [Politecnico di Torino](https://www.polito.it), managed as a Kubernetes cluster, with a total of roughly:

- **20 CPUs**, with 472 cores and 944 threads;
- **5 TB of memory** (RAM);
- **16 GPUs**, with 768 GB of GPU memory;
- **190 TB of storage** (raw capacity).

All the servers are monitored through their baseboard management controllers (BMC), which report health, temperatures, fans and power consumption.

## Network topology

![CrownLabs network topology](/images/infrastructure/network-topology.svg "CrownLabs network topology")

## Server list

| Servers | Model | CPU | CPU Mark per CPU (single-thread / multi-thread) | Cores / threads (per server) | Memory (per server) | GPU | Storage (per server) | Network |
| ------------------------------------------- | ----------------------------- | -------------------------------- | --- | ---------------------------- | ------------------- | --- | ------------------------------------------------------ | -------------------------------------------------------------------------- |
| 4 × Dell (2017) | Dell PowerEdge R740xd | 1 × [Intel Xeon Gold 5120](https://www.intel.com/content/www/us/en/products/sku/120474/intel-xeon-gold-5120-processor-19-25m-cache-2-20-ghz/specifications.html) @ 2.20 GHz | 1,760 / 18,228 | 14 / 28 | 256 GB (8 × 32 GB DDR4, dual rank, 2400 MT/s) | – | 2 × 600 GB + 1 × 1.8 TB SAS HDD, 1 × 2 TB SATA SSD | Broadcom BCM5720 (on motherboard, 4 × 1 GbE), Intel E810-XXV (2 × 25 GbE, PCIe Gen3 x8) |
| 2 × Dell (2021) | Dell PowerEdge R740xd | 2 × [Intel Xeon Gold 6238R](https://www.intel.com/content/www/us/en/products/sku/199345/intel-xeon-gold-6238r-processor-38-5m-cache-2-20-ghz/specifications.html) @ 2.20 GHz | 2,168 / 34,751 | 56 / 112 | 512 GB (8 × 64 GB DDR4, dual rank, 2933 MT/s) | – | 2 × 480 GB + 4 × 1.92 TB SAS SSD | Broadcom BCM5720 (on motherboard, 4 × 1 GbE), Intel E810-XXV (2 × 25 GbE, PCIe Gen3 x8) |
| 2 × HPE (2024) | HPE ProLiant DL380 Gen11 | 2 × [Intel Xeon Gold 5520+](https://www.intel.com/content/www/us/en/products/sku/237561/intel-xeon-gold-5520-processor-52-5m-cache-2-20-ghz/specifications.html) @ 2.20 GHz | 3,216 / 61,227 | 56 / 112 | 512 GB (8 × 64 GB DDR5 ECC, dual rank, 4800 MT/s) | – | 6 × 3.84 TB NVMe SSD (16 GT/s), 2 × 1.92 TB SAS SSD (12 Gb/s) | Broadcom BCM5719 (OCP 3.0 slot, 4 × 1 GbE), Intel E810-XXVDA2 (2 × 25 GbE, PCIe Gen5 x8 slot) |
| 4 × Supermicro (2023) | Supermicro SYS-421GE-TNRT | 2 × [Intel Xeon Gold 6442Y](https://www.intel.com/content/www/us/en/products/sku/232380/intel-xeon-gold-6442y-processor-60m-cache-2-60-ghz/specifications.html) @ 2.60 GHz | 3,268 / 58,534 | 48 / 96 | 512 GB (16 × 32 GB DDR5 ECC, dual rank, 4800 MT/s) | 4 × [NVIDIA A40](https://www.nvidia.com/en-us/data-center/a40/) (48 GB GDDR6 ECC each) | 6 × 3.84 TB SATA SSD (6 Gb/s), 1 × 1.6 TB SAS SSD (12 Gb/s) | Intel X710 (Supermicro AOM-PTG-i2T, 2 × 10GBASE-T), Broadcom BCM57414 (Supermicro AOC-A25G-b2SM, 2 × 25 GbE), Intel E810-C (2 × QSFP28, up to 100 GbE) |

CPU performance scores are taken from [PassMark CPU Benchmarks](https://www.cpubenchmark.net/) and refer to a single CPU; in servers with two CPUs the multi-thread performance is higher, up to about twice the reported value.
