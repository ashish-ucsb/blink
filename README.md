# STM32 Nucleo-F446RE Blink — Getting Started Guide

A complete guide to setting up VS Code for STM32 development and running a blink Hello World on the NUCLEO-F446RE (RET6) board.

---

## 1. Prerequisites & Installation

### STM32CubeMX
The graphical pin configurator and code generator. Required to generate the project boilerplate.

1. Go to [st.com/stm32cubemx](https://www.st.com/en/development-tools/stm32cubemx.html)
2. You will need a free ST account to download — create one if you don't have it
3. Download the installer, extract the archive, and run `SetupSTM32CubeMX-*` (replace `*` with the version number)

### STM32CubeCLT
The command-line toolchain — includes the ARM GCC compiler, ST-LINK flasher, CMake, and Ninja. This is required for VS Code to build and flash your project.

1. Go to [st.com/stm32cubeclt](https://www.st.com/en/development-tools/stm32cubeclt.html)
2. Download and run the installer
3. When asked for the installation location, note the path (default is `C:\ST\STM32CubeCLT_x.x.x\`) — you will need this later
4. The installer automatically adds the tools to your system PATH

### Ninja (via winget)
Even though STM32CubeCLT includes Ninja, it is good practice to also install it system-wide so CMake can always find it.

Open PowerShell and run:

```powershell
winget install Ninja-build.Ninja
```

Restart your terminal after installation.

### Visual Studio Code
Download and install from [code.visualstudio.com](https://code.visualstudio.com) if you haven't already.

---

## 2. VS Code Extensions

Open VS Code, press `Ctrl+Shift+X` to open the Extensions panel, and install the following:

| Extension | Publisher | Purpose |
|---|---|---|
| STM32 VS Code Extension | STMicroelectronics | Project import, build, flash integration |
| C/C++ | Microsoft | IntelliSense, syntax highlighting |
| Cortex-Debug | marus25 | Optional — needed for step-through debugging |

After installing the STM32 extension, you will see a new ST icon in the Activity Bar on the left side of VS Code.

---

## 3. CubeMX Project Generation

> **Important:** Always generate the project in CubeMX first, then import into VS Code. Never create the project directly from VS Code — it will be missing the HAL drivers and pin definitions.

### 3.1 Create a new project

1. Open STM32CubeMX
2. Click **New Project**
3. In the dialog that opens, click the **Board Selector** tab at the top
4. Search for `NUCLEO-F446RE` — you will see multiple variants. Select **NUCLEO-F446RE (RET6)**
5. Click **Start Project**
6. When asked *"Initialize all peripherals with their default mode?"*, click **Yes**

### 3.2 Configure PA5 as the LED output

The green LD2 LED on the Nucleo-F446RE is connected to pin PA5. You need to explicitly configure it as a GPIO output:

1. In the **Pinout & Configuration** view, find pin **PA5** on the chip diagram
2. Click PA5 and select **GPIO_Output**
3. Right-click PA5 → **Enter User Label** → type `LD2`

### 3.3 Project Manager tab

Click the **Project Manager** tab at the top of CubeMX and set the following:

- **Project Name:** `blink` (or your preferred name)
- **Project Location:** choose a folder, e.g. `C:/Users/<you>/stm32_projects`
- **Toolchain / IDE:** select **CMake** from the dropdown

> **Note:** The toolchain **must** be set to CMake. The VS Code extension only works with CMake projects. Do not select STM32CubeIDE or Makefile.

### 3.4 Code Generator tab

Still in Project Manager, click the **Code Generator** sub-tab on the left and select:

- **Copy only the necessary library files**

This copies the HAL driver source files directly into your project folder. Without this, the compiler cannot find the HAL headers and the build will fail.

### 3.5 Generate the code

Click **Generate Code** (top right). Accept any license prompts.

After generation your project folder should look like this:

```
blink/
├── blink.ioc                        ← CubeMX config file (do not delete)
├── CMakeLists.txt                   ← CMake build file
├── Core/
│   ├── Inc/
│   │   └── main.h                  ← contains LD2_Pin, LD2_GPIO_Port defines
│   └── Src/
│       └── main.c                  ← your application code goes here
├── Drivers/
│   ├── STM32F4xx_HAL_Driver/       ← HAL source and headers
│   └── CMSIS/                      ← ARM core headers
└── cmake/                          ← CMake toolchain files
```

> If the `Drivers/` folder is missing, go back to step 3.4 and make sure "Copy only the necessary library files" is selected, then regenerate.

---

## 4. Import into VS Code

1. Open VS Code
2. Click the **STM32 icon** in the Activity Bar on the left
3. Click **Import CMake project**
4. Navigate to your `blink/` folder (the one containing `blink.ioc` and `CMakeLists.txt`) and select it
5. When prompted: Project type = **CMake**, Toolchain = **GCC**
6. Click **Import** then **Open in this window**

VS Code will detect the CMake project and IntelliSense will start indexing. The first time takes around 30 seconds.

---

## 5. Writing main.c

Open `Core/Src/main.c`. The file contains USER CODE comment markers — **always put your code between these markers**. CubeMX will erase anything outside them if you regenerate code.

Your complete `main()` function should look like this:

```c
int main(void)
{
  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();   /* initializes PA5 as output — generated by CubeMX */

  /* USER CODE BEGIN WHILE */
  while (1)
  {
    HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin);
    HAL_Delay(500);   /* 500 ms = blink every half second */
  }
  /* USER CODE END WHILE */
}
```

> **Note:** `LD2_GPIO_Port` and `LD2_Pin` are defined in `Core/Inc/main.h` and resolve to `GPIOA` and `GPIO_PIN_5`. They only exist if you labelled PA5 as `LD2` in CubeMX (step 3.2). If they are undeclared, use `GPIOA` and `GPIO_PIN_5` directly.

---

## 6. Build the Project

1. Press `Ctrl+Shift+P` to open the Command Palette
2. Type **CMake: Build** and press Enter
3. Select the **Debug** preset if asked

The terminal should end with:

```
[21/21] Linking C executable blink.elf
Build finished with exit code 0
```

If you see errors, see the Troubleshooting section below.

---

## 7. Flash to the Board

### 7.1 Create the Flash task

Create a folder called `.vscode` in your project root if it doesn't exist. Inside it, create a file called `tasks.json` with the following content:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Flash",
      "type": "shell",
      "command": "& 'C:\\ST\\STM32CubeCLT_1.21.0\\STM32CubeProgrammer\\bin\\STM32_Programmer_CLI.exe' -c port=SWD -w '${workspaceFolder}/build/Debug/blink.elf' -rst",
      "group": "build",
      "presentation": {
        "reveal": "always",
        "panel": "shared"
      },
      "problemMatcher": []
    }
  ]
}
```

> If your STM32CubeCLT version is different, update the path to match your actual installation folder under `C:\ST\`.

### 7.2 Run the Flash task

1. Plug your Nucleo into your PC via the **ST-LINK USB port** (the connector at the top of the board near the ST-LINK chip — not the CN5 OTG port at the bottom)
2. Press `Ctrl+Shift+P` → type **Tasks: Run Task** → select **Flash**

A successful flash looks like:

```
Device name : STM32F446xx
Memory Programming ...
Download in Progress:
██████████████████████████████████████████████████ 100%
File download complete
MCU Reset
Software reset is performed
```

The green LD2 LED will start blinking immediately after reset.

---

## 8. Troubleshooting

### `LD2_Pin` / `LD2_GPIO_Port` undeclared
PA5 was not labelled in CubeMX. Either go back to CubeMX, label PA5 as `LD2`, and regenerate — or use the raw definitions directly:
```c
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
```

### `MX_GPIO_Init` implicit declaration error
CubeMX did not generate the GPIO init function because PA5 was not configured as a GPIO output. Go back to CubeMX, click PA5, set it to `GPIO_Output`, and regenerate.

### LED not blinking after a successful flash
`MX_GPIO_Init()` is missing from your `main()` call sequence. Without it, PA5 is never configured as an output. Make sure your `main()` calls `MX_GPIO_Init()` before the `while(1)` loop.

### PowerShell error: "Unexpected token '-c'"
You ran the programmer command without the `&` call operator. PowerShell requires `&` before any quoted executable path:
```powershell
& "C:\ST\...\STM32_Programmer_CLI.exe" -c port=SWD ...
```

### Flash fails / ST-LINK not detected
Install the ST-LINK USB drivers from [st.com/stm32cubeprog](https://www.st.com/en/development-tools/stm32cubeprog.html), replug the board, and try again.

### CMake or Ninja not found
Make sure STM32CubeCLT is installed and restart VS Code after installation. Also verify Ninja is on your PATH by running `ninja --version` in a terminal.

### IntelliSense errors on HAL functions
Open the Command Palette and run `C/C++: Reset IntelliSense Database`. Wait ~30 seconds for it to re-index.

### CubeMX does not launch from VS Code
Set the CubeMX path manually in VS Code settings: go to **Settings** → search for **STM32** → set the **CubeMX path** to your CubeMX installation executable.
