Welcome to the `lgbktestr` wiki!

## 目指すもの
```r
remotes::install_github("JK-junkin/lgbktestr")
library(lgbktestr)

# Case 1: Read a directory where all data files are same format
lgbktestr::test_logbooks(dir = "your/directory",  # set directory path
                         fishery = "purse seine", # fishery type logbook treats
                         species = "not-tunas",   # target species logbook treats
                         dictionary = "vessel-license-2020.csv") # a list of ship name and license number

# Case 2: Read a data file
lgbktestr::test_logbook(file = "your/file.foo",  # set file path
                        fishery = "purse seine",
                        species = "not-tunas",
                        dictionary = "vessel-license-2020.csv")
```

## 何を提供してくれるか
データがテストに引っかかった場合、
1. どのファイルの何行目に、どんなエラーがあるかを一覧表（CSVファイル）として出力してくれる。
1. 修正値の候補も提示してくれる。  
1. 空間データは図示してくれる。  

## ワークフロー
![ワークフロー](https://github.com/JK-junkin/lgbktestr/blob/master/data-raw/img_flow.png)