<p align="center">
  <a href="https://discord.gg/8wPbSHUYXs">
    <img src="https://img.shields.io/badge/Discord-Join%20the%20Community-5865F2?logo=discord&logoColor=white" alt="Join the Fl4shMiner Discord">
  </a>
</p>
<img width="1254" height="1254" alt="01_fl4shminer_original_red_gold_dark_background" src="https://github.com/user-attachments/assets/fc85a95e-2138-4d34-9b48-444066f411a1" />

Fl4shMiner is a GPU miner for NVIDIA CUDA and AMD OpenCL devices. It supports Windows and HiveOS and is designed for compatibility with existing mining pools and HiveOS flight sheets.

## Supported Algorithms

- [PearlHash (PRL)](#pearlhash-prl)
- [Cryptix-OX8 (CPAY)](#cryptix-ox8-cpay)
- [SHA256d (CSD)](#sha256d-csd)
- [Parano1d / Poseidon2b (NOID)](#parano1d--poseidon2b-noid)
- [Quantus (QUAN)](#quantus-quan)
- [Proxima (PROX)](#proxima-prox)
- [Tenrai (TRAI)](#tenrai-trai)

## Supported GPUs

### NVIDIA

- GTX 10 Series
- GTX 16 Series
- RTX 20 Series
- RTX 30 Series
- RTX 40 Series
- RTX 50 Series
- NVIDIA CMP Mining GPUs
- NVIDIA Workstation GPUs

> **PearlHash support:** RTX 20 Series (Turing), RTX 30 Series (Ampere), TX 40 Series (Ada Lovelace) and RTX 50 Series (Blackwell). CMP 170 HX.
Additional NVIDIA architectures are planned for future releases.
>
> **Parano1d / NOID support:** RTX 30 Series (SM86), RTX 40 Series (SM89), and RTX 50 Series (SM120).
>
> **Quantus / QUAN support:** RTX 30 Series (SM86), RTX 40 Series (SM89), and RTX 50 Series (SM120).
>
> **Proxima / PROX support:** NVIDIA GTX 10 Series through RTX 50 Series.
>
> **Tenrai / TRAI support:** NVIDIA GTX 10 Series through RTX 50 Series, including CMP 170HX.

### AMD CPAY)

- RX 400 Series
- RX 500 Series
- RX Vega Series
- RX 5000 Series
- RX 6000 Series
- RX 7000 Series
- AMD Workstation GPUs

## Features and Improvements

- Native CUDA builds optimized for Pascal, Turing, Ampere, Ada Lovelace, and Blackwell GPUs.
- PearlHash CUDA kernels optimized for Ampere and Ada Lovelace GPUs.
- Poseidon2b (NOID) CUDA kernels optimized for SM86, SM89, and SM120 GPUs.
- Quantus (QUAN) CUDA kernels optimized for SM86, SM89, and SM120 GPUs.
- Dedicated Proxima (PROX) CUDA kernels for NVIDIA GTX 10 through RTX 50 Series GPUs.
- Optimized Tenrai (TRAI) CUDA kernels with CMP 170HX and mixed-GPU rig support.
- Automatic per-GPU launch tuning for improved out-of-the-box performance.
- Optimized CUDA kernels.
- Faster parallel initialization for multi-GPU rigs.
- HiveOS dashboard statistics support.
- Compatibility with existing mining pools and HiveOS flight sheets.
- NVIDIA CUDA and AMD OpenCL support.

---

---

## PearlHash (PRL)

Fl4shMiner supports PearlHash mining for Pearl (PRL) on NVIDIA RTX 20 Series, RTX 30 Series, RTX 40 Series GPUs and RTX 50 Series GPUs.

### Command-Line Example

```bash
-a pearlhash -pool stratum+tcp://pool.peryn.ai:3333 -w %WAL%.%WORKER_NAME% -pass x
```

Replace `%WAL%` with your PRL wallet address and `%WORKER_NAME%` with the desired name for your mining rig.

### Tested Performance

Hashrates below used Fl4shMiner v1.6.3.

| GPU | Hashrate | Core Clock Offset | Locked Core Clock | Memory Clock | Power Limit |
|---|---:|---:|---:|---:|---:|
| RTX 3060 Ti | ~74.70 TH/s | +225 MHz | 1850 MHz | Locked at 810 MHz | 125 W |
| RTX 3070 | ~87.00 TH/s | +250 MHz | 1850 MHz | Locked at 810 MHz | 150 W |
| RTX 3080 | ~125.00 TH/s | +250 MHz | 1800 MHz | Locked at 810 MHz | 210 W |
| RTX 3080 Ti | ~141.71 TH/s | +250 MHz | 1740 MHz | Locked at 810 MHz | 224 W |
| RTX 4090 | ~345.00 TH/s | +300 MHz | 2655 MHz | Locked at 810 MHz | 344 W |

Pool shares were accepted with zero rejected shares during testing.

> Performance may vary depending on GPU model, silicon quality, driver version, operating system, cooling, and overclock settings.

### Developer Fee

PearlHash mining for PRL includes a **1.5% developer fee**.

### HiveOS Configuration

[View or download the PearlHash (PRL) HiveOS configuration](configs/hiveos/fl4shminer-prl.json)

Import `fl4shminer-prl.json` into HiveOS to create the preconfigured flight sheet.

[Back to Supported Algorithms](#supported-algorithms)

---

## Cryptix-OX8 (CPAY)

Cryptix-OX8, also known as Cryptix, is supported on both NVIDIA and AMD GPUs.

### Command-Line Example

```bash
-a cryptix -pool stratum+tcp://cytx.baikalmine.com:9010 -w %WAL%.%WORKER_NAME% -pass x
```

### Tested Performance

| GPU | Hashrate | Core Clock Offset | Locked Core Clock | Memory Clock | Power Limit |
|---|---:|---:|---:|---:|---:|
| Radeon RX 5700 XT | ~50.0 MH/s | N/A | 1850 MHz | 1 MHz | 140 W |
| GTX 1080 Ti | ~58.0 MH/s | +150 MHz | 1825 MHz | -2000 MHz | 200 W |
| RTX 3060 Ti | ~108.0 MH/s | +200 MHz | 1825 MHz | Locked at 5001 MHz | 140 W |
| RTX 3070 | ~125.0 MH/s | +200 MHz | 1750 MHz | Locked at 5001 MHz | 155 W |
| RTX 3080 | ~179.5 MH/s | +200 MHz | 1725 MHz | Locked at 5001 MHz | 250 W |
| RTX 3080 Ti | ~211.0 MH/s | +175 MHz | 1710 MHz | Locked at 5001 MHz | 260 W |
| RTX 4090 | ~460.0 MH/s | +200 MHz | 2700 MHz | Locked at 5001 MHz | 360 W |

Pool shares were accepted with zero rejected shares during testing.

> Performance may vary depending on GPU model, silicon quality, driver version, operating system, cooling, and overclock settings.

### Developer Fee

Cryptix-OX8 mining includes a **1% developer fee**.

### HiveOS Configuration

[View or download the Cryptix-OX8 HiveOS configuration](configs/hiveos/fl4shminer-cryptix.json)

Import `fl4shminer-cryptix.json` into HiveOS to create the preconfigured flight sheet.

[Back to Supported Algorithms](#supported-algorithms)

---

## SHA256d (CSD)

Fl4shMiner supports SHA256d mining for CSD on NVIDIA GPUs.

### Command-Line Example

```bash
-a csd -pool stratum+tcp://csd-us-east.lproute.com:8760 -w 0xYOUR_WALLET_ADDRESS.WORKER_NAME -pass x
```

Replace `0xYOUR_WALLET_ADDRESS` with your CSD wallet address and `WORKER_NAME` with the desired name for your mining rig.

### Tested Performance

| GPU | Hashrate | Core Clock Offset | Locked Core Clock | Memory Clock | Power Limit |
|---|---:|---:|---:|---:|---:|
| GTX 1080 Ti | ~1.90 GH/s | +150 MHz | 1911 MHz | Locked at 810 MHz | 205 W |
| RTX 3060 Ti | ~1.90 GH/s | +200 MHz | 1825 MHz | Locked at 810 MHz | 100 W |
| RTX 3070 | ~2.17 GH/s | +200 MHz | 1825 MHz | Locked at 810 MHz | 115 W |
| RTX 3080 | ~3.43 GH/s | +200 MHz | 1800 MHz | Locked at 810 MHz | 299 W |
| RTX 3080 Ti | ~4.07 GH/s | +200 MHz | 1800 MHz | Locked at 810 MHz | 220 W |
| RTX 4090 | ~9.60 GH/s | +200 MHz | 2800 MHz | Locked at 5001 MHz | 389 W |

Pool shares were accepted with zero rejected shares during testing.

> Performance may vary depending on GPU model, silicon quality, driver version, operating system, cooling, and overclock settings.

### Developer Fee

SHA256d mining for CSD includes a **1% developer fee**.

### HiveOS Configuration

[View or download the SHA256d (CSD) HiveOS configuration](configs/hiveos/fl4shminer-csd.json)

Import `fl4shminer-csd.json` into HiveOS to create the preconfigured flight sheet.

[Back to Supported Algorithms](#supported-algorithms)

---

## Parano1d / Poseidon2b (NOID)

Fl4shMiner supports Poseidon2b mining for NOID on NVIDIA RTX 30 Series, RTX 40 Series, and RTX 50 Series GPUs. Native CUDA kernels are provided for SM86, SM89, and SM120, with automatic architecture dispatch and workload tuning.

Supported algorithm aliases are `noid`, `no1d`, `parano1d`, and `poseidon2b`. The implementation includes full 128-bit nonce handling with CPU/GPU result verification.

### Command-Line Example

```bash
-a noid -pool stratum+ssl://eu.innovlab.cc:19601 -w "%WALLET%.%WORKER%" -pass x
```

Use your NOID wallet address as the login and payout address. Optional worker names use the `wallet.worker` format.

### Tested Performance

| GPU | Hashrate | Core Clock | Memory Clock | Power | Efficiency |
|---|---:|---:|---:|---:|---:|
| RTX 3080 Ti | ~88.03 MH/s | 1860 MHz | 810 MHz | 297.60 W | 0.296 MH/s/W |
| RTX 4090 | ~203.90 MH/s | 2580 MHz | 5001 MHz | 376.60 W | 0.541 MH/s/W |
| RTX 5070Ti | ~115.27 MH/s | 2705 MHz | 810 MHz | 217.90 W | 0.529 MH/s/W |

> NOID figures above are fixed-work engineering measurements. Live pool results may be lower during normal node proof-preparation gaps.
>
> Performance may vary depending on GPU model, silicon quality, driver version, operating system, cooling, and overclock settings.

### Developer Fee

Poseidon2b mining for NOID includes a **3% developer fee**, calculated from completed work.

### Integration

Fl4shMiner supports [InnovLab Pool](https://innovlab.cc) directly.

- Endpoint: `stratum+ssl://eu.innovlab.cc:19601`
- Your NOID wallet address is your login and payout address.
- Optional worker names use `wallet.worker`.

[Back to Supported Algorithms](#supported-algorithms)

---

## Quantus (QUAN)

Fl4shMiner supports [Quantus](https://www.quantus.com) mining on NVIDIA RTX 30 Series, RTX 40 Series, and RTX 50 Series GPUs. Native CUDA kernels are provided for SM86, SM89, and SM120, with automatic architecture dispatch and workload tuning.

Supported algorithm aliases are `quantus` and `quan`.

### Command-Line Examples

**QuanPool**

```bash
-a quan -pool mainnet.quanpool.com:9834 -w %WALLET%.%WORKER% -pass x
```


Use your QUAN wallet address as the login and payout address. Optional worker names use the `wallet.worker` format.

### Tested Performance

| GPU | Hashrate |
|---|---:|
| RTX 3080 Ti | 640+ MH/s |
| RTX 4090 | 1.40+ GH/s |

> Performance may vary depending on GPU model, silicon quality, driver version, operating system, cooling, and overclock settings.

### Developer Fee

Quantus mining includes a **1.5% developer fee**.

### Pool Integration

- QuanPool endpoint: `mainnet.quanpool.com:9834`
- InnovLab endpoint: `us.innovlab.cc:17601`
- Kryptex endpoint: `qtc.kryptex.network:7049`

### HiveOS Configuration

[View or download the Quantus (QUAN) HiveOS configuration](configs/hiveos/fl4shminer-quan.json)

Import `fl4shminer-quan.json` into HiveOS to create the preconfigured flight sheet.

[Back to Supported Algorithms](#supported-algorithms)

---

## Proxima (PROX)

Fl4shMiner supports Proxima (PROX) mining with dedicated CUDA kernels on NVIDIA GPUs from the GTX 10 Series through the RTX 50 Series.

### Command-Line Examples

**Windows**

```bash
fl4shminer.exe -a prox --pool stratum+tcp://POOL_HOST:PORT -w YOUR_PROX_ADDRESS.worker1
```

**Linux**

```bash
./fl4shminer -a prox --pool stratum+tcp://POOL_HOST:PORT -w YOUR_PROX_ADDRESS.worker1
```

Replace `POOL_HOST:PORT` with your pool's endpoint and `YOUR_PROX_ADDRESS` with your Proxima wallet address. On Windows, you can also run `Start-Mining.bat`, select **PROX**, choose a pool, and enter your address.

### Tested Performance

Benchmarks below were measured on **InnovLab** and **K1Pool** with locked core clocks.

| GPU | Hashrate |
|---|---:|
| RTX 5070 Ti | ~10.1 GH/s |
| RTX 4090 | ~17.0 GH/s |
| RTX 3080 Ti | ~7.35 GH/s |
| RTX 2060 SUPER | ~2.59 GH/s |
| GTX 1080 Ti | ~3.30 GH/s |

> Performance can be lower on other pools (for example, approximately 6.8 GH/s on the RTX 3080 Ti). Results also vary with GPU model, clocks, driver, operating system, and cooling.

### Developer Fee

Proxima mining includes a **1% developer fee**.

### Pool Integration and Tuning

Fl4shMiner supports **InnovLab, K1Pool, Cryo Pool, HimPool, proximamine, and Suprnova**.

- `--eco` locks GPU memory clocks to **405 MHz** to reduce power consumption.
- Use `stratum+ssl://` instead of `stratum+tcp://` for pools that require TLS.
- Suprnova uses your pool token as `--pass`; K1Pool supports a Kr account or a PROX wallet address as the login.
- Automatic pool selection chooses the fastest available server. During mining, Fl4shMiner can switch between servers of the same pool on InnovLab, HimPool, and K1Pool.
- Add `--pool-auto-region=false` to disable automatic region switching.

### HiveOS Configuration

[View or download the Proxima (PROX) HiveOS configuration](configs/hiveos/fl4shminer-prox.json)

Import `fl4shminer-prox.json` into HiveOS to create the preconfigured flight sheet.

[Back to Supported Algorithms](#supported-algorithms)

---

## Tenrai (TRAI)

Fl4shMiner supports Tenrai mainnet mining on NVIDIA GTX 10 Series through RTX 50 Series GPUs, including the CMP 170HX. Tenrai support was introduced in v1.6.7, with further kernel optimizations and improved mixed-GPU rig support in v1.6.8.

Supported algorithm aliases are `tenq` and `trai`.

### Command-Line Examples

**Windows**

```bash
fl4shminer.exe -a tenq --pool stratum+tls://trai.suprnova.cc:8686 -w YOUR_TENRAI_WALLET.worker1 -pass x
```

**Linux**

```bash
./fl4shminer -a tenq --pool stratum+tls://trai.suprnova.cc:8686 -w YOUR_TENRAI_WALLET.worker1 -pass x
```

Replace `YOUR_TENRAI_WALLET` with your TRAI wallet address and `worker1` with your preferred worker name. Tenrai is also available in Guided Setup and the Web Dashboard.

### Tested Performance

Fl4shMiner v1.6.8 includes improved Tenrai kernel performance across supported NVIDIA GPUs. Detailed per-GPU benchmark results will be added when available.

### Developer Fee

Tenrai mining includes a **2% developer fee**.

### Pool Integration

Fl4shMiner includes built-in support for the following Tenrai mining pools:

- Suprnova
- Tenrai Pool
- AriaPool
- InnovLab
- InnovPool
- NushyPool
- MineBTQ

Suprnova TLS endpoint: `stratum+tls://trai.suprnova.cc:8686`.

### HiveOS Configuration

[View or download the Tenrai (TRAI) HiveOS configuration](configs/hiveos/fl4shminer-trai.json)

Import `fl4shminer-trai.json` into HiveOS to create the preconfigured flight sheet.

[Back to Supported Algorithms](#supported-algorithms)
