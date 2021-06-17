# Reference

Раздел содержит краткое описание переменных [сборочного окружения](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#%D0%A1%D0%B1%D0%BE%D1%80%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D0%BE%D0%BA%D1%80%D1%83%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-construction-environment) (СО), билдеров, вспомогательных функций и других средств, необходимых для работы системы сборки.

Пользовательский скрипт, содержащий сценарии сборки, может изменять значения переменных СО по своему усмотрению в целях более тонкой настройки или для удовлетворения личных предпочтений.

Переменные СО, билдеры, псевдобилдеры, сканеры сгруппированы в модули, оформленные специальным образом. В терминах `SCons` эти модули называются инструментами (Tools).

# Tool 'vivado'

## Environment variables

```python
#-------------------------------------------------------------------------------
#
#    External Environment
#
XILINX_VIVADO = os.environ['XILINX_VIVADO']
VIVADO        = os.path.join(XILINX_VIVADO, 'bin', 'vivado')
```

### Переменные общего назначения

Name            | Description                            | Default value
----------------|----------------------------------------|-----
VIVADO_PROJECT_NAME | Название проекта САПР Vivado | 'vivado_project'
TOP_NAME | Имя модуля верхнего уровня | 'top'
DEVICE | Наименование ПЛИС | 'xc7a200tfbg676-2'
VIVADO_PROJECT_MODE | Режим работы с САПР. В настоящее время поддерживается только Project Mode | True
SYNCOM | Команда запуска САПР в пакетном режиме | VIVADO + ' -mode batch '
SYNSHELL | Команда запуска САПР в интерактивном режиме | VIVADO + ' -mode tcl '
SYNGUI | Команда запуска САПР в графическом режиме | VIVADO + ' -mode gui '
SYN_TRACE | Опция управления трассировкой команд |  ' -notrace'
SYN_JOURNAL | Опция ведения журнала | ' -nojournal'
VERBOSE | Управляет печатью полной командной строки выполняемого действия | True

### Директории и пути

Name            | Description                            | Default value
----------------|----------------------------------------|-----
ROOT_PATH | Корневая директория проекта | os.path.abspath(str(Dir('#')))
CFG_PATH | Директория текущего сборочного варианта | os.path.abspath(os.curdir)
SETTINGS_SEARCH_PATH | Список путей, по которым осуществляется поиск конфигурационных файлов во время работы сканера (обработка секции `import` в конфигурационных файлах | env['CFG_PATH']
BUILD_SRC_PATH | Директория, куда помещаются сгенерированные исходные файлы (*.svh, *.tcl) | os.path.join(root_dir, 'build', os.path.basename(cfg_name), 'src')
BUILD_SYN_PATH | Директория, в которой создаётся исполнительное окружение для синтеза (проект, IP ядра и т.п.) | os.path.join(root_dir, 'build', os.path.basename(cfg_name), 'syn')
IP_OOC_PATH | Директория для IP ядер, скриптов, библиотеки симуляционных моделей | os.path.join(env['BUILD_SYN_PATH'], 'ip_ooc')
INC_PATH | Список путей, в которых производится поиск включаемых файлов. Поиск автоматически выполняется в директориях, где расположены исходные файлы, и `INC_PATH` дополняет этот список элементами, в которых исходных файлов нет, но есть включаемые — например, `BUILD_SRC_PATH` | ''
IP_SCRIPT_DIRNAME     | Имя директории, в которую помещаются скрипты для обслуживания IP ядер. Сама директория располагается в `IP_OOC_PATH`  | '_script'


### Расширения файлов

Name            | Description                            | Default value
----------------|----------------------------------------|-----
CONFIG_SUFFIX         | конфигурационные файлы  | 'yml'
TOOL_SCRIPT_SUFFIX    | скрипты  | 'tcl'
IP_CORE_SUFFIX        | IP ядра  | 'xci'
DCP_SUFFIX            | Design Checkpoint. Архив, содержащий результат работы САПР: синтезированный проект, разведённый, синтезированное IP ядро и т.п.  | 'dcp'
BITSTREAM_SUFFIX      | выходной файл  | 'bit'
CONSTRAINTS_SUFFIX    | констрейны  | 'xdc'
VIVADO_PROJECT_SUFFIX | проект Vivado  | 'xpr'
V_SUFFIX              | Verilog  | 'v'
SV_SUFFIX             | SystemVerilog  | 'sv'
V_HEADER_SUFFIX       | Verilog header  | 'vh'
SV_HEADER_SUFFIX      | SystemVerilog header  | 'svh'
USER_DEFINED_PARAMS   | Пользовательские параметры, передаваемые на этап создания проекта САПР путём создания соответствующих переменных в скрипте, который создаёт проект Vivado  | {}

## Builders

Перечислены [билдеры](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#builders) и [псевдобилдеры](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#%D0%9F%D1%81%D0%B5%D0%B2%D0%B4%D0%BE%D0%B1%D0%B8%D0%BB%D0%B4%D0%B5%D1%80%D1%8B). Билдеры как правило не используются напрямую, т.к. они имеют вполне определённый интерфейс запуска, который далеко не всегда удобен, поэтому в скрипте сборочных сценариев используются как правило псевдобилдеры, которые по сути являются "обёртками" вокруг самих билдеров.

***

### IpCreateScript

<ins>True builder</ins>

Генерирует `Tcl` скрипт, с помощью которого создаётся IP ядро. 

***

### IpCreateScripts
<ins>Pseudo-builder</ins> 

Генерирует `Tcl` скрипты для создания IP ядер из списка конфигурационных файлов. Создаёт скрипты по схеме `<name>-create.tcl`. Использует билдер `IpCreateScript`.

Пример использования:

```python
ip = read_sources('ip.yml')
...
IP_Create_Scripts = envx.IpCreateScripts(ip)
```

***
### IpSynScript
<ins>True builder</ins>

Генерирует скрипт для out-of-context синтеза IP ядра.

***
### IpSynScripts
<ins>Pseudo-builder</ins> 

Генерирует `Tcl` скрипты для синтеза IP ядер из списка конфигурационных файлов. Создаёт скрипты по схеме `<name>-syn.tcl`. Использует билдер `IpSynScript`.

Пример использования:

```python
ip = read_sources('ip.yml')
...
IP_Syn_Scripts = envx.IpSynScripts(ip)
```
***

### IpCreate
<ins>True builder</ins>

Создаёт IP ядро.

***
### CreateIps
<ins>Pseudo-builder</ins> 

Создаёт IP ядра по списку скриптов, сгенерированны с помощью `IpCreateScripts`. Использует билдер `IpCreate`.

Пример использования:

```python
IP_Cores = envx.CreateIps(IP_Create_Scripts)
```

***
### IpSyn
<ins>True builder</ins>

Синтезирует IP ядро в режиме out-of-context.

***
### SynIps
<ins>Pseudo-builder</ins> 

Синтезирует IP ядра, используя в качестве зависимостей скрипты, созданные `IpSynScrips` и файлы самих IP ядер. Использует билдер `IpSyn`.

Пример использования:

```python
IP_OOC_Syn = envx.SynIps(IP_Syn_Scripts, IP_Cores)
```

***
### CfgParamsHeader
<ins>True builder</ins>

Создаёт HDL заголовочный файл с параметрами, взятыми из указанных конфигурационных файлов.

***
###  CreateCfgParamsHeader
<ins>Pseudo-builder</ins> 

Может принимать в качестве зависимостей строку с именами файлов, разделёнными пробелом, или список. Создаёт полный (абсолютный) путь для каждого файла и вызывает билдер `CfgParamsHeader`.

Пример использования:

```python
hdl_param_deps = 'main.yml clk.yml'
...
CfgParamsHeader = envx.CreateCfgParamsHeader(os.path.join(envx['BUILD_SRC_PATH'], 'cfg_params.svh'), hdl_param_deps)
```
***

### CfgParamsTcl
<ins>True builder</ins>

Создаёт `Tcl` файл с параметрами, взятыми из указанных конфигурационных файлов.

***
### CreateCfgParamsTcl
<ins>Pseudo-builder</ins> 

Может принимать в качестве зависимостей строку с именами файлов, разделёнными пробелом, или список. Создаёт полный (абсолютный) путь для каждого файла и вызывает билдер `CfgParamsTcl`.

Пример использования:

```python
CfgParamsTcl = envx.CreateCfgParamsTcl(os.path.join(envx['BUILD_SRC_PATH'], 'cfg_params.tcl'), 'params.yml')
```
***

### VivadoProject
<ins>True builder</ins>

Создаёт проект САПР Vivado.

***
### CreateVivadoProject
<ins>Pseudo-builder</ins> 

Принимает в качестве зависимостей исходные файлы HDL, файлы констрейнов и IP ядер. Генерирует имя целевого файла, обрабатывает список зависимостей, формируя полные (абсолютные) пути для каждого файла HDL и констрейнов, подготавливает результирующий список и вызывает билдер `VivadoProject`. Целевым файлом является `<project name>.prj`, который является копией `project name>.xpr`. Такое решение используется по той причине, что САПР Vivado в процессе работы постоянно изменяет `xpr` файл, что делает его непригодным в качестве цели для системы сборки. С другой стороны, целевой файл должен быть релевантным к изменениям настроек проекта, т.к. система сборки проверяет актуальность файла по MD хэшу. Копия файла проекта достаточно хорошо отвечает вышеперечисленным требованиям.

Пример использования:

```python
xpr_hook       = read_sources('xpr_hook.yml')
...
xpr_deps = 'src_syn.yml xdc.yml'.split() + xpr_hook
...
VivadoProject = envx.CreateVivadoProject(xpr_deps , IP_Cores)
```

***
### SynthVivadoProject
<ins>True builder</ins>

Выполняет синтез проекта. Целевым файлом является `<top name>`.dcp, расположенный в `<project name>.runs/synth_1`.

***
### LaunchSynthVivadoProject
<ins>Pseudo-builder</ins> 

Осуществляет подготовку и запуск проекта на синтез. Принимает в качестве зависимостей целевой файл проекта и перечень исходных файлов, который может быть представлен в виде строки с именами файлов, разделёнными пробелом, либо в виде списка. Запускает билдер `SynthVivadoProject`.

Пример использования:

```python
src_syn  = read_sources('src_syn.yml')
xdc      = read_sources('xdc.yml')
...
syn_deps = src_syn + xdc
...
VivadoProject      = envx.CreateVivadoProject(xpr_deps , IP_Cores)
...
SynthVivadoProject = envx.LaunchSynthVivadoProject(VivadoProject, syn_deps)

```
***
### ImplVivadoProject
<ins>True builder</ins>

Производит этапы размещения и разводки проекта (place and route). Целевым файлом является битстрим `<project name>.runs/impl_1/<top level>.bit`

***
### LaunchImplVivadoProject
<ins>Pseudo-builder</ins> 

Выполняет формирование целевого пути и запускает билдер `ImplVivadoProject`.

Пример использования:

```python
SynthVivadoProject = envx.LaunchSynthVivadoProject(VivadoProject, syn_deps)
ImplVivadoProject  = envx.LaunchImplVivadoProject(SynthVivadoProject)
```

***
### OpenVivadoProject
<ins>True builder</ins>

Запускает САПР Vivado в графическом режиме с переходом в директорию проекта и загрузкой проекта. При этом проверяются зависимости и при необходимости выполняется сборка по всей цепочке. Типовой сценарий построен так, что при запуске проекта в графическом режиме проверяется актуальность целевого файла проекта и целевых файлов синтезированных IP ядер. Смысл этого в том, чтобы когда проект запущен в графическом режиме, все "пререквизиты" (проект и IP ядра)  были в актуальном состоянии, и пользователь сразу мог приступить к синтезу проекта, не ожидая завершение посторонних заданий (которые в том числе "засоряют" лог сообщений), и, самое главное, чтобы всё требуемое было в актуальном состоянии, чтобы пользователю не нужно было следить за этим, поменяв тот или иной параметр [сборочного варианта](https://github.com/fpga-lib/site_scons/wiki/Build-Variants).

***
### LaunchOpenVivadoProject
<ins>Pseudo-builder</ins> 

Запускает билдер `OpenVivadoProject` с фиктивной целью, что вынуждает билдер всегда включать цель в граф зависимостей как находящуюся в неактуальном состоянии.

Пример использования:

```python
VivadoProject      = envx.CreateVivadoProject(xpr_deps , IP_Cores)
...
OpenVivadoProject  = envx.LaunchOpenVivadoProject(VivadoProject)
```

***

# Tool 'questa'

## Environment variables

Пользовательский скрипт должен предоставить следующие внешние переменные сборочного окружения, необходимые для работы инструмента:

Name                 | Description                            | Default value
---------------------|----------------------------------------|-----
QUESTABIN            | Путь до директории с бинарными файлами симулятора (vlog, vlib, vmap) | None
QUESTASIM            | Команда (скрипт) для запуска симулятора в графическом режиме         | None

Обе переменные проверяются при запуске, и если любая из них не определена, сборочная система завершает работу с ошибкой. Определить обе переменные удобно в корневом скрипте `SConstruct`, например:

```python
#-------------------------------------------------------------------------------
#
#    Environment
#
MENTOR = os.environ['MENTOR']

envx = Environment() #( tools = {} )

envx['ENV']['PATH']    = os.environ['PATH']
envx['ENV']['CAD']     = os.environ['CAD']
envx['ENV']['DISPLAY'] = os.environ['DISPLAY']
envx['ENV']['HOME']    = os.environ['HOME']
envx['QUESTABIN']      = os.path.join(MENTOR, 'questa', 'questasim', 'bin')
envx['QUESTASIM']      = os.path.join(MENTOR, 'questa.sh')
```

В данном примере запуск инструмента в графическом режиме осуществляется с помощью скрипта `questa.sh` приблизительно такого содержания:

```
#!/bin/sh

export MGLS_LICENSE_FILE=<path-to-license-file>
<path-to-bin-dir>/vsim $@
```

### Вспомогательный командный скрипт

Симулятор используется в non-project режиме и управляется из консоли (transcript window). Доступные действия:

* Compile Work Library, команда консоли 'c';
* Start simulation, команда консоли 's [cfg]', где `cfg` — имя конфигурации, которая есть простой `do` скрипт (`Tcl`) с перечислением команд, которые требуется запустить после остановки прогона симулятора;
* Restart simulation, команда консоли 'r' ('rr' со сбросом текущего лога transcript);
* Show Simulation Results, команда консоли 'show_res <arg>', где `arg` — имя конфигурации (см. выше).

Для поддержки этой функциональности система сборки содержит соответствующий файл `questa.tcl`. Этот же скрипт используется и для пакетного запуска, при этом симулятору передаётся соответствующая команда ('c', 's').

### Переменные общего назначения

```python
root_dir = str(env.Dir('#'))
cfg_name = os.path.abspath(os.curdir)
```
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
VLOGCOM              | компилятор языка `Verilog/SystemVerilog`| os.path.join(QUESTA, 'vlog')
VLIBCOM              | утилита создания библиотеки | os.path.join(QUESTA, 'vlib')
VMAPCOM              | утилита, выполняющая отображение логического имени библиотеки на физический файл | os.path.join(QUESTA, 'vmap')
VSIMCOM              | симулятор | os.path.join(QUESTA, 'vsim')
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

### IpSimLibScript
<ins>True builder</ins> 

Генерирует скрипт для компиляции симуляционной модели IP ядра.

***

### IpSimLibScripts
<ins>Pseudo-builder</ins> 

Производит генерирование набора скриптов для компиляции симуляционных моделей IP ядер из списка целевых файлов IP ядер, созданных средствами инструмента 'vivado'. Генерируемые скрипты именуются по схеме `<name>-ipsim.do`. Вызывает билдер `IpSimLibScript`.

Пример использования:

```python
IP_Create_Scripts  = envx.IpCreateScripts(ip)
IP_Cores           = envx.CreateIps(IP_Create_Scripts)
...
IP_SimLib_Scripts  = envx.IpSimLibScripts(IP_Cores)
```

***

### IpSimLib
<ins>True builder</ins> 

Осуществляет создание симуляционной библиотеки, отображение логического имени на физический файл, компиляцию симуляционных моделей из скриптов компиляции, созданных с помощью `IpSimLibScripts`.

***

### CompileSimLib
<ins>Pseudo-builder</ins> 

Формирует имя целевой директории симуляционной библиотеки библиотеки. Запускает билдер `IpSimLib`, который выполняет основную работу.

Пример использования:

```python
IP_SimLib_Scripts  = envx.IpSimLibScripts(IP_Cores)
IP_SimLib          = envx.CompileSimLib(IP_SimLib_Scripts)
```

***

### WorkLib
<ins>True builder</ins> 

Создаёт рабочую библиотеку симулятора (и производит все связанные с этим действия), генерирует файл с параметрами запуска симулятора `handoff.do` (опции запуска, списки исходных файлов и директорий поиска включаемых файлов, переменные и т.д.) и производит собственно компиляцию библиотеки.

***

### CompileWorkLib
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

### QuestaGui
<ins>True builder</ins> 

Выполняет переход к исполнительному окружению симулятора (env['BUILD_SIM_PATH']) и запускает симулятор в графическом режиме.

***

### LaunchQuestaGui
<ins>Pseudo-builder</ins> 

Вызывает билдер `QuestaGui`, передавая фиктивную цель, что вынуждает всегда запускать действие билдера.

Пример использования:

```python
LaunchQuestaGui = envx.LaunchQuestaGui()
```

***

### QuestaRun
<ins>True builder</ins> 

Производит прогон симуляционной сессии в пакетном режиме (в консоли). Для этого сначала делается переход в директорию с исполнительным окружением симулятора, после чего непосредственно запускается симулятор в пакетном режиме.

***

### LaunchQuestaRun
<ins>Pseudo-builder</ins> 

Вызывает билдер `QuestaRun`, передавая фиктивную цель, что вынуждает всегда запускать действие билдера.

Пример использования:

```python
LaunchQuestaRun    = envx.LaunchQuestaRun()
```

# Вспомогательные и служебные средства

## Модуль utils
***
#### pexec(cmd, wdir = os.curdir)

Process execute. Функция осуществляет запуск внешнего процесса, производит вычитывание его выходного буфера и печатает полученное в консоль. По окончании работы процесса функция возвращает код завершения, полученный от процесса.

***
#### print_info(text), print_action(text), print_error(text), print_success(text)

Группа функций, предназначенная для печати информационных сообщений. Выводят на экран сообщения в цветном виде, каждая своим цветом.

Name | Color
-----|------
info | LIGHTCYAN
action | LIGHTGREEN
error | LIGHTRED
success | GREEN

***
#### colorize(text, color)

Раскрашивает строку в указанный цвет. Поддерживаются цвета: 'red', 'green', 'yelllow'.

***
#### clog2(n: int) -> int

Функция возвращает результат ceil(log2(int). Функциональный аналог системной функции `$clog2()` языка `SystemVerilog`.

***

#### max_str_len(x)

Функция получает список строк и возвращает длину самой длинной. Используется как правило при формировании скриптов для одинакового выравнивания правых частей выражений.

***
#### search_file(fn, search_root='')

Осуществляет рекурсивный поиск файла по имени, начиная с пути `search_root` (если не указан, то с текущего). Возвращает полный (абсолютный) путь файла. Используется главным образом для поиска конфигурационных файлов внутри сборочных вариантов.

***
#### class Dict2Class(object)

Принимает словарь, конструирует объект класса с членами, имена которых соответствуют ключам словаря, а значения — соответствующим значениям ключей. Позволяет получать объекты с нотацией доступа `<name.member>` на уровне скрипта сценариев сборки. Например:

```python
...
cfg  = import_config('main.yml')  # import_config  возвращает словарь
...
envx['TOP_NAME']            = cfg.TOP_NAME
envx['TESTBENCH_NAME']      = cfg.TESTBENCH_NAME
...
```

***
#### read_config(fn: str, param_sect='parameters', search_root='')

Читает секцию конфигурационного файла (по умолчанию секцию `parameters`), возвращает словарь, содержащий имена и значения параметров, описанных в указанной секции конфигурационного файла.

***
#### import_config(fn: str)

Аналог функции `read_config()`, возвращающая объект класса `Dict2Class`.

***
#### read_ip_config(fn, param_sect, search_root='')

Функция читает конфигурационный файл, описывающий свойства IP ядра, возвращает словарь, содержащий тип IP ядра и его конфигурационные параметры.

***
#### read_src_list(fn: str, search_root='')

Рекурсивно ищет конфигурационный файл со списком файлов (как правило это исходные файлы разных типов — HDL, констрейны и т.д.), читает его возвращает список файлов, описанный в секции `sources`. Является вспомогательной.

***
#### read_sources(fn)

Функция использует `read_src_list()` для получения списка файлов, преобразует пути файлов в абсолютные, возвращает полученный список.

***
#### get_dirs(flist)

Возвращает список директорий из списка файлов. Такой список директорий нужен, как правило, для организации поиска включаемых файлов, которые могут находиться в тех же директориях, что и сами исходные файлы. По сути это простой способ организовать поиск включаемых файлов во всех директориях с исходными файлами.

***
#### get_name(path)

Принимает абсолютный или относительный путь, возвращает имя файла (без расширения).

***
#### create_dirs(dirs)

Принимает список путей директорий, создаёт указанные директории.

***

# Advanced Topics

## Пользовательский билдер

Иногда возникает необходимость добавить сборку цели по зависимости, для которых нет готового билдера. Например, в проекте требуется генерировать вспомогательный файл, создаваемый из некоторых параметров. Для этого `SCons` предоставляет те же средства, что и используются при описании инструментов сборки (Tools). 

Следующий пример демонстрирует технологию создания пользовательского билдера (и псевдобилдера) для создания текстового файла, описывающего Capability Structure. Зависимостями служат конфигурационные файлы. 

Весь процесс состоит из описания:

* исполнительной функция (action);
* функции-псевдобилдера;
* функции-инициализатора, создающей билдер и псевдобилдер.

### Исполнительная функция, которая выполняет требуемые технические действия

```python
#-------------------------------------------------------------------------------
#
#   Capability structure create utility
#

from utils import *

#-------------------------------------------------------------------------------
#      
#   Action
#
def capstruct(target, source, env):
  
    cfg0 = import_config(str(source[0]))
    cfg1 = import_config(str(source[1]))
    
    trg = target[0]
    
    print('create auxiliary file:     \'' + trg.name + '\'')

    ...  # processing configuration parameters from cfg0 and cfg1        

#-----------------------------------------------------------
#      
#   Create output file
#         
    text  = ...  # create contents of the output file
    
    with open(str(trg), 'w') as out:
        out.write(text)
#-------------------------------------------------------------------------------
```

### Функция-псевдобилдер, предоставляющая удобный интерфейс

```python
#-------------------------------------------------------------------------------
def create_capstruct(env, trg, src):
    
    source = []
    for s in src:
        source.append( search_file(s, env['CFG_PATH']) )
        
    return env.CapStruct(trg, source)    
        
#-------------------------------------------------------------------------------
```

### Функция-инициализатор

Здесь создаётся объект-билдер, который далее добавляется к списку билдеров текущего сборочного окружения. Затем в СО добавляется функция-псевдобилдер.

```python
#-------------------------------------------------------------------------------
def init(env):
    CapStruct = Builder(action = capstruct)

    env.Append(BUILDERS = {'CapStruct' : CapStruct})

    env.AddMethod(create_capstruct, 'CreateCapStruct')

#-------------------------------------------------------------------------------
```

### Применение в скрипте сценариев сборки

Весь код помещается в один файл — например, `capstruct.py`, после чего использование в скрипте сборочных сценариев выглядит так:

```python
import os
import capstruct

...

Import('envx')

envx.Tool('vivado')
envx.Tool('questa')

...

capstruct.init(envx)

...

CapStruct = envx.CreateCapStruct(os.path.join(envx['BUILD_SRC_PATH'], 'capstruct.txt'), ['cfg0.yml', 'cfg1.yml'])
...
envx.Alias('capstruct',  CapStruct)
...
```

