# Custom Linux Kernel System Calls

A step-by-step guide and C implementation for adding a custom `x86_64` system call (`matrix_copy`) to the Linux kernel, along with user-space C test programs to verify execution across the user–kernel boundary.

**Tech Stack:** C · Linux Kernel (`x86_64`, `SYSCALL_DEFINE4`, `copy_from_user` / `copy_to_user`) · GCC · GNU Make · GRUB / `mkinitcpio`

![Architecture Overview](docs/architecture.png)

## Highlights

- **Custom 2D Matrix Copy Syscall ([`Syscall/System_call.c`](Syscall/System_call.c)):** Defines `SYSCALL_DEFINE4(matrix_copy, float**, matrix1, float**, matrix2, int, row, int, column)` to safely copy a `row × column` float matrix from user space into a temporary kernel buffer via `copy_from_user()` and back to `matrix2` via `copy_to_user()`.
- **Fault Handling & Kernel Logging:** Returns `-EFAULT` if either memory transfer fails; otherwise logs completion with `printk()` and returns `0`.
- **User-Space Verification:** Includes [`Testing/demo.c`](Testing/demo.c) (invokes syscall `550` with a `2 × 3` float matrix and prints the result) and [`Testing/report.c`](Testing/report.c) (minimal smoke test for checking a registered syscall ID).
- **Detailed Walkthroughs:** Code-level breakdown in [`Syscall/README.md`](Syscall/README.md) and full assignment report in [`Write-up-for-Q2.pdf`](Write-up-for-Q2.pdf).

### `matrix_copy` Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `matrix1` | `float**` | Pointer to source matrix in user space |
| `matrix2` | `float**` | Pointer to destination matrix in user space |
| `row` | `int` | Number of matrix rows |
| `column` | `int` | Number of matrix columns |

## Repository Structure

```text
Custom_System_Calls/
├── Syscall/
│   ├── System_call.c      # SYSCALL_DEFINE4(matrix_copy, ...) kernel implementation
│   └── README.md          # Line-by-line explanation of the syscall
├── Testing/
│   ├── demo.c             # User-space test invoking matrix_copy (ID 550)
│   └── report.c           # Minimal syscall availability smoke test
├── Images/                # Reference screenshots (definition, syscall table, output)
├── docs/
│   └── architecture.png   # User-to-kernel syscall flow diagram
├── Write-up-for-Q2.pdf    # Full kernel build & verification write-up
└── README.md
```

## Getting Started

### 1. Download & Extract Linux Kernel Source

```bash
wget https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.17.4.tar.xz
sudo tar -xvf linux-4.17.4.tar.xz -C /usr/src
cd /usr/src/linux-4.17.4
```

> *(Replace `4.17.4` with your target kernel version, e.g. `5.14.3` or `5.19.9`, consistently across the steps below.)*

### 2. Add the System Call & Register It

1. Open `kernel/sys.c` and append the `SYSCALL_DEFINE4(matrix_copy, ...)` function from [`Syscall/System_call.c`](Syscall/System_call.c):
   ```bash
   sudo nano kernel/sys.c
   ```
2. Open the `x86_64` syscall table and append a tab-separated entry at the end using the next available syscall number (e.g., `550`):
   ```bash
   sudo nano arch/x86/entry/syscalls/syscall_64.tbl
   ```
   ```text
   550	common	matrix_copy	sys_matrix_copy
   ```

<details>
<summary>Reference screenshots (<code>kernel/sys.c</code> &amp; <code>syscall_64.tbl</code>)</summary>

![Syscall Definition](Images/syscall_defination.png)

![Syscall Table Entry](Images/table.png)

</details>

### 3. Configure, Compile & Install the Kernel

From the root of the extracted kernel source directory:

```bash
sudo make menuconfig
sudo make -j$(nproc)
sudo make modules_install install
```

On Arch-based distributions (using `mkinitcpio` and GRUB), copy the kernel image, generate the initramfs, update GRUB, and reboot:

```bash
sudo cp -v arch/x86/boot/bzImage /boot/vmlinuz-sam
sudo ls /usr/lib/modules
sudo mkinitcpio -k <kernel-version> -g /boot/initramfs-sam.img
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo reboot
```

### 4. Test from User Space

Update the syscall ID macro (`SYS_matrix_copy` in [`Testing/demo.c`](Testing/demo.c) or `__NR_identity` in [`Testing/report.c`](Testing/report.c)) to match the number you registered in `syscall_64.tbl`, then compile and run:

```bash
gcc Testing/demo.c -o demo
./demo
```

<details>
<summary>Sample test output</summary>

![Demo Output](Images/testing.png)

</details>

## Author

- **Harjeet Singh Yadav** ([@harjeet-blue](https://github.com/harjeet-blue)) — IIIT-Delhi (CSAI)
