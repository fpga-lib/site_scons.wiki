# Tool 'questa'

## Environment variables

Пользовательский скрипт должен предоставить следующие внешние переменные сборочного окружения, необходимые для работы инструмента:

Name                 | Description                            | Default value
---------------------|----------------------------------------|---------------
MENTOR               | Путь до директории с установленными продуктами Mentor | os.environ['MENTOR'] — переменная окружения должна быть определена на используемом хосте
MGLS_LICENSE_FILE    | Путь до файла лицензии симулятора      | os.path.join(MENTOR, 'license.dat')
QUESTABASE           | Путь до коренной директории используемой версии симулятора |os.path.join(MENTOR, QUESTA_TOOL_VERSION, 'questasim')
QUESTABIN            | Путь до директории с бинарными файлами симулятора (vlog, vlib, vmap) | os.path.join(QUESTABASE, 'bin')
QUESTASIM            | Команда (скрипт) для запуска симулятора в графическом режиме         | os.path.join(QUESTABASE, 'linux_x86_64', 'vsim')
VENDOR_LIB_PATH      | Путь до директории, содержащей скомплированные библиотеки производителя ПЛИС | os.path.join( os.path.dirname(env['QUESTASIM']), 'vendor', 'xlib', 'func')

Переменные `QUESTABIN`, `QUESTASIM` проверяются при запуске, и если любая из них не определена, сборочная система завершает работу с ошибкой.  Переменная `VENDOR_LIB_PATH` так же проверяется на наличие, и если не определена, то ей присваивается значение по умолчанию.

Определить переменные удобно в сборочном скрипте, например:

```python
#-------------------------------------------------------------------------------
#
#    Environment
#
envx['ENV']['DISPLAY']            = os.environ['DISPLAY']
envx['ENV']['HOME']               = os.environ['HOME']
envx['ENV']['XILINX']             = env.XILINX
envx['ENV']['MENTOR']             = env.MENTOR
envx['ENV']['MGLS_LICENSE_FILE']  = env.MGLS_LICENSE_FILE
envx['ENV']['XILINX_VIVADO']      = env.XILINX_VIVADO
envx['XILINX_VIVADO']             = env.XILINX_VIVADO
envx['XILINX_HLS']                = env.XILINX_HLS
envx['QUESTABIN']                 = env.QUESTABIN
envx['QUESTASIM']                 = env.QUESTASIM
envx['VENDOR_LIB_PATH']           = env.VENDOR_LIB_PATH
```

где `env` — объект с параметрами, получаемый:

```python
env = import_config('env.yml')
```

а конфигурационный файл `env.yml` представляет собой нечто подобное:

```yaml
#
#   env.yml
#
parameters:
    XILINX              : = os.environ['XILINX']
    MENTOR              : = os.environ['MENTOR']

    XILINX_TOOL_VERSION : '2021.2'
    QUESTA_TOOL_VERSION : '2021.1'

    XILINX_VIVADO       : = os.path.join(XILINX, 'Vivado', XILINX_TOOL_VERSION)
    XILINX_HLS          : = os.path.join(XILINX, 'Vitis_HLS', XILINX_TOOL_VERSION)

    MGLS_LICENSE_FILE   : = os.path.join(MENTOR, 'license.dat')
    QUESTABASE          : = os.path.join(MENTOR, QUESTA_TOOL_VERSION, 'questasim')
    QUESTABIN           : = os.path.join(QUESTABASE, 'bin')
    QUESTASIM           : = os.path.join(QUESTABASE, 'linux_x86_64', 'vsim')

    VENDOR_LIB_NAME     : = 'xlib-vv' + XILINX_TOOL_VERSION + '-qs' + QUESTA_TOOL_VERSION
    VENDOR_LIB_PATH     : = os.path.join(MENTOR, 'vendor', VENDOR_LIB_NAME, 'func')

    EXTERNAL_LIB        : = os.environ['EXTERNAL_LIB']
```

Директория, на которую указывает `VENDOR_LIB_PATH`, должна содержать следующий перечень библиотек:

```
.
├── secureip
├── simprims_ver
├── unifast
├── unifast_ver
├── unimacro
├── unimacro_ver
├── unisim
├── unisims_ver
├── xilinx_vip
└── xpmlib
```
Указанный перечень библиотек, кроме `xpmlib` может быть создан путём запуска в консоли `Vivado` команды:

```tcl
compile_simlib -force -language verilog -language vhdl -dir <path-to-target-dir> -simulator questa -simulator_exec_path <path-to-simulator-bin-dir> -library all -family all -no_ip_compile
```

`xpmlib` можно создать с помощью shell скрипта:

```bash
#!/bin/sh

MENTOR_QUESTA=<path-to-questa-bin-dir>
XILINX_VIVADO=<path-to-xilinx-home>/Vivado/<version-number>

$MENTOR_QUESTA/vlog -work xpmlib -64 -sv -O5 -mfcu \
 $XILINX_VIVADO/data/ip/xpm/xpm_cdc/hdl/xpm_cdc.sv \
 $XILINX_VIVADO/data/ip/xpm/xpm_memory/hdl/xpm_memory.sv \
 $XILINX_VIVADO/data/ip/xpm/xpm_fifo/hdl/xpm_fifo.sv
```

Из описанных переменных окружения далее строятся все пути к исполняемым файлам внешних инструментов.

### Вспомогательный командный скрипт

Симулятор используется в non-project режиме и управляется из консоли (transcript window). Доступные действия:

* Compile Work Library, команда консоли 'c';
* Start simulation, команда консоли 's [cfg]', где `cfg` — имя конфигурации, которая есть простой `do` скрипт (`Tcl`) с перечислением команд, которые требуется запустить после остановки прогона симулятора;
* Restart simulation, команда консоли 'r' ('rr' со сбросом текущего лога transcript);
* Show Simulation Results, команда консоли 'show_res <arg>', где `arg` — имя конфигурации (см. выше).

Для поддержки этой функциональности система сборки содержит соответствующий файл `questa.tcl`. Этот же скрипт используется и для пакетного запуска, при этом симулятору передаётся соответствующая команда ('c', 's').

### Переменные общего назначения

Name                 | Description                            | Default value
---------------------|----------------------------------------|-----
TESTBENCH_NAME       | Имя модуля тестбенча |'top_tb'
CFG_NAME             | имя текущего варианта | cfg_name
IP_SIMLIB_NAME       | имя библиотеки симуляционных моделей IP ядер | 'ipsimlib'
SIM_WORKLIB_NAME     | имя рабочей симуляционной библиотеки проекта | 'wlib'
SIM_CMD_SCRIPT       | путь к скрипту поддержки работы симулятора `questa.sh` | os.path.abspath(search_file('questa.tcl', root_dir))
SIM_SCRIPT_SUFFIX    | расширение файлов скриптов симулятора | 'do'

### Внешние инструменты

Name                 | Description                             | Default value
---------------------|-----------------------------------------|-----
VLOGCOM              | компилятор языка `Verilog/SystemVerilog`| os.path.join(env['QUESTABIN'], 'vlog')
VCOMCOM              | компилятор языка `VHDL`                 | os.path.join(env['QUESTABIN'], 'vcom')
VLIBCOM              | утилита создания библиотеки | os.path.join(env['QUESTABIN'], 'vlib')
VMAPCOM              | утилита, выполняющая отображение логического имени библиотеки на физический файл | os.path.join(env['QUESTABIN'], 'vmap')
VSIMCOM              | симулятор | os.path.join(env['QUESTABIN'], 'vsim')
VERBOSE              | управляет печатью команд при запуске целей на сборку | True       
VLOG_FLAGS           | опции комиплятора языков `Verilog/SystemVerilog` | ' -incr -sv -mfcu'
VLOG_OPTIMIZATION    | опции оптимизации компилятора языков `Verilog/SystemVerilog` | ' -O5'
env['VOPT_FLAGS']    | опции `vopt` | ''

В случае использования синтеза от `Xilinx` на этапе elaboration необходимо загружать файл глобальных сигналов:

```python
if 'vivado' in env['TOOLS']:
    env['VOPT_FLAGS'] = ' glbl'
```

### Директории и пути

Name            | Description                            | Default value
----------------|----------------------------------------|-----
SIM_INC_PATH         | список путей для поиска включаемых файлов | ''
BUILD_SIM_PATH       | путь, по которому формируется исполнительное окружение для выполнения задач моделирования | os.path.join(root_dir, 'build', os.path.basename(cfg_name), 'sim')
IP_SIMLIB_PATH       | путь к библиотеке симуляционных моделей IP ядер | os.path.join(env['IP_OOC_PATH'], env['IP_SIMLIB_NAME'])
IP_SIM_SRC_LIST_PATH | путь к вспомогательным файлам, содержащим перечни файлов с симуляционными моделями IP ядер | os.path.join(root_dir, 'site_scons', 'ip_simsrc_list_xilinx')

## Builders

Перечислены [билдеры](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#builders) и [псевдобилдеры](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#%D0%9F%D1%81%D0%B5%D0%B2%D0%B4%D0%BE%D0%B1%D0%B8%D0%BB%D0%B4%D0%B5%D1%80%D1%8B). Билдеры как правило не используются напрямую, т.к. они имеют вполне определённый интерфейс запуска, который далеко не всегда удобен, поэтому в скрипте сборочных сценариев используются как правило псевдобилдеры, которые по сути являются "обёртками" вокруг самих билдеров.

***

### `IpSimLib`
<ins>True builder</ins> 

Осуществляет создание симуляционной библиотеки, отображение логического имени на физический файл, компиляцию симуляционных моделей IP ядер из скриптов компиляции, созданных с помощью команды `export_simulation` Vivado.

***

### `CompileSimLib`
<ins>Pseudo-builder</ins> 

Формирует имя целевой директории симуляционной библиотеки библиотеки. Запускает билдер `IpSimLib`, который выполняет основную работу.

Пример использования:

```python
IP_Cores   = envx.CreateIps(IP_Create_Scripts)
...
IP_SimLib  = envx.CompileSimLib(IP_Cores)

```

***

### `WorkLib`
<ins>True builder</ins> 

Создаёт рабочую библиотеку симулятора (и производит все связанные с этим действия), генерирует файл с параметрами запуска симулятора `handoff.do` (опции запуска, списки исходных файлов и директорий поиска включаемых файлов, переменные и т.д.) и производит собственно компиляцию библиотеки.

***

### `CompileWorkLib`
<ins>Pseudo-builder</ins> 

Формирует имя целевой директории рабочей библиотеки симулятора, создаёт эту директорию и запускает билдер `WorkLib`.

Пример использования:

```python
src_syn = read_sources('src_syn.yml')
src_sim = read_sources('src_sim.yml')
...
WLib    = envx.CompileWorkLib(src_syn + src_sim)
```

***

### `QuestaGui`
<ins>True builder</ins> 

Выполняет переход к исполнительному окружению симулятора (env['BUILD_SIM_PATH']) и запускает симулятор в графическом режиме.

***

### `LaunchQuestaGui`
<ins>Pseudo-builder</ins> 

Вызывает билдер `QuestaGui`, передавая фиктивную цель, что вынуждает всегда запускать действие билдера.

Пример использования:

```python
LaunchQuestaGui = envx.LaunchQuestaGui()
```

***

### `QuestaRun`
<ins>True builder</ins> 

Производит прогон симуляционной сессии в пакетном режиме (в консоли). Для этого сначала делается переход в директорию с исполнительным окружением симулятора, после чего непосредственно запускается симулятор в пакетном режиме.

***

### `LaunchQuestaRun`
<ins>Pseudo-builder</ins> 

Вызывает билдер `QuestaRun`, передавая фиктивную цель, что вынуждает всегда запускать действие билдера.

Пример использования:

```python
LaunchQuestaRun    = envx.LaunchQuestaRun()
```
***
