# Reference

Раздел содержит краткое описание переменных [сборочного окружения](https://github.com/fpga-lib/site_scons/wiki/%D0%A1%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8#%D0%A1%D0%B1%D0%BE%D1%80%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D0%BE%D0%BA%D1%80%D1%83%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-construction-environment) (СО) и других средств, необходимых для работы системы сборки. Пользовательский скрипт, содержащий сценарии сборки, может изменять значения переменных СО по своему усмотрению в целях более тонкой настройки или для удовлетворения личных предпочтений.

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
BUILD_SRC_PATH | Директория, куда помещаются сгенерированные исходные файлы (*.svh, *.tcl) | os.path.join(root_dir, 'build', os.path.basename(cfg_name), 'src')
BUILD_SYN_PATH | Директория, в которой создаётся исполнительное окружение для синтеза (проект, IP ядра и т.п.) | os.path.join(root_dir, 'build', os.path.basename(cfg_name), 'syn')
IP_OOC_PATH | Директория для IP ядер, скриптов, библиотеки симуляционных моделей | os.path.join(env['BUILD_SYN_PATH'], 'ip_ooc')
INC_PATH | Список путей, в которых производится поиск включаемых файлов. Поиск автоматически выполняется в директориях, где расположены исходные файлы, и `INC_PATH` дополняет этот список элементами, в которых исходных файлов нет, но есть включаемые — например, `BUILD_SRC_PATH` | ''
IP_SCRIPT_DIRNAME     | Имя директории, в которую помещаются скрипты для обслуживания IP ядер | '_script'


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

***

### IpCreateScript

<ins>True builder</ins>

Генерирует `Tcl` скрипт, с помощью которого создаётся IP ядро. 

***

### IpCreateScripts

<ins>Pseudo-builder</ins> 

Генерирует `Tcl` скрипты для создания IP ядер из списка конфигурационных файлов. Создаёт скрипты по схеме `<name>-create.tcl`.

***
### IpSynScript
***
### IpSynScripts
***
### IpCreate
***
### CreateIps
***
### IpSyn
***
### CreateIps
***
### CfgParamsHeader
***
###  CreateCfgParamsHeader
***
### CfgParamsTcl
***
### CreateCfgParamsTcl
***
### VivadoProject
***
### CreateVivadoProject
***
### SynthVivadoProject
***
### LaunchSynthVivadoProject
***
### ImplVivadoProject
***
### LaunchImplVivadoProject
***
### OpenVivadoProject
***
### LaunchOpenVivadoProject
***

## Tool 'questa'