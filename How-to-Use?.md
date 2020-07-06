Here are the syntax to use the scripts.<br> 
## mt_read/mt_modify usage examples<br>
### Changing symbol<br>
`$ mt_read -i EURUSD1.hst -t hst-header | grep symbol`<br>
`symbol = EURUSD`<br>
`$ mt_modify -i EURUSD1.hst -t hst-header -m symbol=XXXYYY`<br>
`$ mt_read -i EURUSD1.hst -t hst-header | grep symbol`<br>
`symbol = XXXYYY`<br>
### Modifying test date<br>
`$ mt_read -i EURUSD1_0.fxt -t fxt-header | grep ^testBeginDate`<br>
`testBeginDate = 2018-01-01 22:00:00`<br>
`$ mt_modify -i EURUSD1_0.fxt -t fxt-header -m "testBeginDate=2018-01-02 23:00:00"`<br>
`$ mt_read -i EURUSD1_0.fxt -t fxt-header | grep ^testBeginDate`<br>
`testBeginDate = 2018-01-02 23:00:00`<br>
### Modifying float type<br>
`$ mt_read -i EURUSD1_0.fxt -t fxt-header | grep pointSize    `<br>
`pointSize = 1e-05`<br>
`$ mt_modify -i EURUSD1_0.fxt -t fxt-header -m pointSize=0.01`<br>
`$ mt_read -i EURUSD1_0.fxt -t fxt-header | grep ^pointSize`<br>
`pointSize = 0.01`<br>
### Modifying HCC header values<br>
`$ /opt/scripts/py/mt_read.py -i EURUSD1.hcc -t hcc-header | grep name`<br>
`name = History`<br>
`$ /opt/scripts/py/mt_modify.py -i EURUSD1.hcc -t hcc-header -m name=Foo`<br>
`$ /opt/scripts/py/mt_read.py -i EURUSD1.hcc -t hcc-header | grep name`<br>
`name = Foo`<br>
### Modifying server files (.srv)<br>
`$ mt_read -i FILE.srv -t srv | grep serverName`<br>
`serverName = SomeValue`<br>
`$ mt_modify -i FXCM-USDDemo01.srv -t srv -m serverName=Foo`<br>
`ser`verName = Foo<br>

## Key group param is only used for symbols.raw file format, where symbol entries are grouped.<br>

### Modifying digits for specific symbol in symbols.raw<br>
### Docker example:<br>

`% docker run -it ea31337/ea-tester bash`<br>
`/opt/scripts$ source .funcs.cmds.inc.sh`<br>
`$ cd ~/.wine/drive_c/MetaTrader*`<br>
`$ find . -name "sym*"`<br>
`./history/symbolsets`<br>
`./history/default/symbols.raw`<br>
`./history/symbols.raw`<br>

`$ mt_read -f ./history/symbols.raw -t symbols-raw | grep ^name`<br>
`... (these are group names, each pair-group have some settings) ...`<br>
`name = EURAUD`<br>
`name = EURCAD`<br>
`name = EURCHF`<br>
`name = EURGBP`<br>
`name = EURJPY`<br>
`name = EURNZD`<br>
`name = EURUSD`<br>
`...`<br>

`$ mt_read -f ./history/symbols.raw -t symbols-raw | grep -A5 EURUSD`<br>
`name = EURUSD`<br>
`description = Euro vs US Dollar`<br>
`altName =`<br>
`baseCurrency = EUR`<br>
`group = 0`<br>
`digits = 4`<br>

`$ mt_read -f ./history/symbols.raw -t symbols-raw | grep -A5 GBPUSD`<br>
`name = GBPUSD`<br>
`description = Great Britain Pound vs US Dollar`<br>
`altName =`<br>
`baseCurrency = GBP`<br>
`group = 0`<br>
`digits = 4`<br>

`$ mt_modify -f ./history/symbols.raw -t symbols-raw -k EURUSD -m digits=5`<br>

`$ mt_read -f ./history/symbols.raw -t symbols-raw | grep -A5 EURUSD`<br>
`name = EURUSD`<br>
`description = Euro vs US Dollar`<br>
`altName =`<br>
`baseCurrency = EUR`<br>
`group = 0`<br>
`digits = 5 // <-- We've just changed digits to 5 for EURUSD only.`<br>

Related: [EA31337/EA-Tester#154](https://github.com/EA31337/EA-Tester/issues/154)