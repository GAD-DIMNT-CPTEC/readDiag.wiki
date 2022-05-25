# readDiag

Esta é uma ferramenta para a leitura dos arquivos diagnósticos do GSI diretamente no python. Com ela é possível acessar as informações dos dados convencionais e de radiância, bem como obter o valor do impacto para cada instrumento de observação.

## Obtenção e instalação

O readDiag não é dependente de nenhuma biblioteca externa, somente recomenda-se ter instalado na máquina a última versão no Anaconda Python, com os pacotes Pandas, Numpy, GeoPandas e MatplotLib.

**Obtenção:**
```
svn export https://svn.cptec.inpe.br/readdiag/tag/readDiag-1.0.0
```

**Compilação e instalação:**
```
cd readDiag-1.0.0
python setup.py build
python setup.py install
```

## Uso do readDiag

Nos passos anteriores foi apresentada a forma de obtenção e instalação do pacote readDiag. A seguir será demostrado o uso básico do pacote.

O primeiro passo é carregar o pacote no ambiente python. Uma vez que o ambiente python já esteja em execução basta importar o pacote:

```
$ python

Python 3.7.6 (default, Jan  8 2020, 19:59:22) 
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
>>> import gsidiag as gd
```
O pacote readDiag le todas as informações contidas nos arquivos diagnósticos gerados pelo GSI, tanto convencionais, quando não convencionais (radiância). De uma forma geral os diagnósticos dos dados convencionais estão contidos em um único arquivo, por exemplo:

```
diag_conv_01.2020013112
```

Este arquivo corresponde aos dados diagnósticos dos instrumentos convencionais (veja a palavra `conv`), relativos ao primeiro outerloop (veja o número `_01`) para o dia 2020013112.

Para acessarmos as informações contidas neste arquivo, basta executarmos o seguinte método:

```
>>> conv = gd.read_diag('diag_conv_01.2020013112')
```

A variável `conv` é um objeto que conterá toda a informação disponibilizada dentro do arquivo diag. Neste objeto podemos acessar as seguintes informações:

* `conv.nVars`: Número de variáveis contidas no arquivo diagnóstico;
* `conv.varNames`: Nome das variáveis contidas no arquivo diagnóstico;
* `conv.obsInfo`: Este é o pandas DataFrame que contém as informações diagnósticas disponibilizadas dentro do arquivo.

Vejamos:

```
>>> print(conv.nVars)
>>> 4
```

```
>>> print(conv.varNames)
>>> ['ps', 't', 'q', 'uv']
```

```
>>> print(conv.obsInfo)
{'uv': kx            281                                                                      ...    246                                                                               
diag          lat    lon    elev          prs     hgt   press   time pbqc iuse  iusev  ...   time  pbqc iuse  iusev     wpbqc   inp_err   adj_err   end_err       robs       omf
0      -72.000000   2.52  1290.0   808.313232  1300.0   800.0 -180.0  9.0 -1.0  101.0  ... -122.0  15.0 -1.0  100.0  3.980615  0.035714  0.035714  0.035714  28.687998 -2.066430
1      -72.000000   2.52  1290.0   808.244141  1300.0   800.0 -120.0  9.0 -1.0  101.0  ... -122.0   2.0 -1.0  100.0  3.980229  0.035714  0.035714  0.035714  24.525978 -1.793637
2      -72.000000   2.52  1290.0   808.174988  1300.0   800.0  -60.0  9.0 -1.0  101.0  ... -122.0   2.0 -1.0  100.0  3.980583  0.035714  0.035714  0.035714  37.521175  1.907445
3      -70.760002  11.83   123.0   934.294495   133.0   900.0    0.0  9.0 -1.0  101.0  ... -122.0   2.0 -1.0  100.0  3.980632  0.035714  0.035714  0.035714  37.596321  1.647879
4      -33.080002  18.02     6.0  1007.875427    16.0  1000.0 -180.0  9.0 -1.0  101.0  ... -122.0   2.0 -1.0  100.0  3.980093  0.035714  0.035714  0.035714  27.295734 -2.124523
...           ...    ...     ...          ...     ...     ...    ...  ...  ...    ...  ...    ...   ...  ...    ...       ...       ...       ...       ...        ...       ...
114851        NaN    NaN     NaN          NaN     NaN     NaN    NaN  NaN  NaN    NaN  ...    NaN   NaN  NaN    NaN       NaN       NaN       NaN       NaN        NaN       NaN
114852        NaN    NaN     NaN          NaN     NaN     NaN    NaN  NaN  NaN    NaN  ...    NaN   NaN  NaN    NaN       NaN       NaN       NaN       NaN        NaN       NaN
114853        NaN    NaN     NaN          NaN     NaN     NaN    NaN  NaN  NaN    NaN  ...    NaN   NaN  NaN    NaN       NaN       NaN       NaN       NaN        NaN       NaN
114854        NaN    NaN     NaN          NaN     NaN     NaN    NaN  NaN  NaN    NaN  ...    NaN   NaN  NaN    NaN       NaN       NaN       NaN       NaN        NaN       NaN
114855        NaN    NaN     NaN          NaN     NaN     NaN    NaN  NaN  NaN    NaN  ...    NaN   NaN  NaN    NaN       NaN       NaN       NaN       NaN        NaN       NaN

[114856 rows x 336 columns]}
```

Note que o objeto `conv.obsInfo` é um DataFrame MultiIndex do Pandas e que para cada variável é possível identificar o seu `kx` correspondente e as informações diagnósticas. Por exemplo, para acessar os informações diagnósticas da variábel `ps` correspondente ao `kx 181` basta fazer o seguinte:

```
>>> conv.obsInfo['ps'][181]
diag         lat    lon    elev         prs     hgt  press   time  pbqc  iuse  iusev     wpbqc  inp_err  adj_err       end_err        robs        omf
0     -72.000000   2.52  1290.0  846.000000  1290.0  800.0 -180.0   2.0   1.0    0.0  3.968861      1.0      1.0  3.928262e-01  846.000000   3.048708
1     -72.000000   2.52  1290.0  846.299988  1290.0  800.0 -120.0   2.0   1.0    0.0  3.886104      1.0      1.0  4.020967e-01  846.299988   3.454040
2     -72.000000   2.52  1290.0  846.400024  1290.0  800.0  -60.0   2.0   1.0    0.0  3.738159      1.0      1.0  4.130486e-01  846.400024   3.697692
3     -70.760002  11.83   123.0  977.799988   123.0  900.0    0.0   2.0   1.0    0.0  3.999575      1.0      1.0  5.659065e-01  977.799988   0.830273
4     -33.080002  18.02     6.0  961.900024     6.0  900.0 -180.0   2.0  -1.0    0.0  1.000000      1.0      1.0  2.938736e-39  961.900024 -50.753036
...          ...    ...     ...         ...     ...    ...    ...   ...   ...    ...       ...      ...      ...           ...         ...        ...
48075        NaN    NaN     NaN         NaN     NaN    NaN    NaN   NaN   NaN    NaN       NaN      NaN      NaN           NaN         NaN        NaN
48076        NaN    NaN     NaN         NaN     NaN    NaN    NaN   NaN   NaN    NaN       NaN      NaN      NaN           NaN         NaN        NaN
48077        NaN    NaN     NaN         NaN     NaN    NaN    NaN   NaN   NaN    NaN       NaN      NaN      NaN           NaN         NaN        NaN
48078        NaN    NaN     NaN         NaN     NaN    NaN    NaN   NaN   NaN    NaN       NaN      NaN      NaN           NaN         NaN        NaN
48079        NaN    NaN     NaN         NaN     NaN    NaN    NaN   NaN   NaN    NaN       NaN      NaN      NaN           NaN         NaN        NaN
```

e para acessar o valor da observação (coluna `robs`), faça o seguinte:

```
>>> conv.obsInfo['ps'][181]['robs']
0        846.000000
1        846.299988
2        846.400024
3        977.799988
4        961.900024
            ...    
48075           NaN
48076           NaN
48077           NaN
48078           NaN
48079           NaN
```

para saber todos os `kx's` disponíveis para a variável `ps` utilize a seguinte instrução:

```
>>> conv.obsInfo['ps'].columns.levels[0]
Int64Index([181, 180, 120, 187, 183], dtype='int64', name='kx')
```

e para saber quais são as informações diagnósticas

```
>>> conv.obsInfo['ps'].columns.levels[1]
Index(['lat', 'lon', 'elev', 'prs', 'hgt', 'press', 'time', 'pbqc', 'iuse',
       'iusev', 'wpbqc', 'inp_err', 'adj_err', 'end_err', 'robs', 'omf'],
      dtype='object', name='diag')
```

Note que nos valores de diagóstico não há nenhuma menção ao impácto dos dados no processo de assimilação de dados. Isto ocorre pois para o cálculo do impacto é necessária a informação do arquivo do primeiro outerloop e dos último outerloop, somente assim a coluna correspondente ao impacto é disponibilizada:

```
>>> conv=gd.read_diag('diag_conv_01.2020013112','diag_conv_03.2020013112')
>>> conv.obsInfo['ps'].columns.levels[1]
Index(['lat', 'lon', 'elev', 'prs', 'hgt', 'press', 'time', 'pbqc', 'iuse',
       'iusev', 'wpbqc', 'inp_err', 'adj_err', 'end_err', 'robs', 'omf', 'oma',
       'imp', 'dfs'],
      dtype='object', name='diag')
```

No exemplo acima foram abertos dois arquivos diagnósticos convencionais correspondentes ao primeiro outerloop (`diag_conv_01.2020013112`) e ao último outerloop (`diag_conv_03.2020013112`). Após verificou-se quais informações diagnósticas estão disponíveis, e note que foram acrescentadas as informações `oma`, `imp` e `dfs`. As duas últimas informações são relacionadas ao diagnóstico do impacto.

### Uso de dados de Radiância

Da mesma forma como é acessado os dados convencionais, pode utilizar o readDiag para acessar os dados não convencionais de radiância. A principal diferença ocorre no fato dos arquivos de radiância serem separados por sensor e plataforma satelital, ou seja, existe um arquivo sepaparado para cada combinação de sensor e plataforma. Por exemplo, para o sensor _Advanced Microwave Sounding Unit-A (AMSU-A)_ há pelo menos 4 plataformas satelitais, NOAA-15, NOAA-18, NOAA-19 e METOP-A, assim existem 4 arquivos separados contendo a informação diagnóstica do uso destes dados no GSI:

* `diag_amsua_n15.YYYYMMDDHH`;
* `diag_amsua_n18.YYYYMMDDHH`;
* `diag_amsua_n19.YYYYMMDDHH`;
* `diag_amsua_metop-a.YYYYMMDDHH`.

Ao invés de acessarmos um arquivo por vez, é possível passar uma list de plataformas satelitais para o readDiag, assim ele busca todos os aquivos e gera um único objeto contendo a informação de base de dados. Para isto utiliza-se uma máscara no nome do arquivo (`%e`) e gera-se uma lista com os nomes dos sensores e satélites, da seguinte forma:

```
>>> isis = ['amsua_n15','amsua_n18','amsua_n19','amsua_metop-a']
>>> rad  = gd.read_diag('diag_%e_01.2020013112','diag_%e_03.2020013112', isisList=isis)
```

Da mesma forma que para os dados convencionais, há variáveis para acessar as informações sobre os dados de satélite:

* `rad.nVars`: Número de sensores contidas no pandas DataFrame criado a partir da lista de arquivos diagnósticos;
* `rad.varNames`: Nome dos sensores disponíveis;
* `rad.obsInfo`: Este é o pandas DataFrame que contém as informações diagnósticas disponibilizadas dentro do arquivo.

```
>>> print(rad.nVars)
1
```

```
>>> print(rad.varNames)
['amsua']
```

```
print(rad.obsInfo)
{'amsua': SatId         n15                                                      ...     metop-a                                                                                
diag          lat     lon      elev nchan      time iuse  idqc errinv  ...      tb_obs       omf   omf_nobc     emiss       oma   oma_nobc           imp           dfs
0       71.230598  2.5288  0.001764   1.0 -1.595278  1.0  50.0    0.0  ...  262.820007 -3.716679 -12.171387  0.955727 -3.075957 -11.427141 -1.000000e+15 -1.000000e+15
1       71.230598  2.5288  0.001764   2.0 -1.595278  1.0  50.0    0.0  ...  261.970001 -1.981022 -11.192812  0.952682 -1.204089 -10.391637 -1.000000e+15 -1.000000e+15
2       71.230598  2.5288  0.001764   3.0 -1.595278  1.0  50.0    0.0  ...  264.200012  0.460057  -5.257665  0.940958  0.936961  -4.716846 -1.000000e+15 -1.000000e+15
3       71.230598  2.5288  0.001764   4.0 -1.595278  1.0  50.0    0.0  ...  257.529999  1.173935  -1.383871  0.939167  1.395374  -1.169740 -1.000000e+15 -1.000000e+15
4       71.230598  2.5288  0.001764   5.0 -1.595278  1.0  50.0    0.0  ...  243.759995  0.071790  -1.441529  0.938530  0.033674  -1.408890 -1.000000e+15 -1.000000e+15
...           ...     ...       ...   ...       ...  ...   ...    ...  ...         ...       ...        ...       ...       ...        ...           ...           ...
139075        NaN     NaN       NaN   NaN       NaN  NaN   NaN    NaN  ...         NaN       NaN        NaN       NaN       NaN        NaN           NaN           NaN
139076        NaN     NaN       NaN   NaN       NaN  NaN   NaN    NaN  ...         NaN       NaN        NaN       NaN       NaN        NaN           NaN           NaN
139077        NaN     NaN       NaN   NaN       NaN  NaN   NaN    NaN  ...         NaN       NaN        NaN       NaN       NaN        NaN           NaN           NaN
139078        NaN     NaN       NaN   NaN       NaN  NaN   NaN    NaN  ...         NaN       NaN        NaN       NaN       NaN        NaN           NaN           NaN
139079        NaN     NaN       NaN   NaN       NaN  NaN   NaN    NaN  ...         NaN       NaN        NaN       NaN       NaN        NaN           NaN           NaN

[139080 rows x 68 columns]}
```