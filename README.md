# rime-ukrainian

**Ukrainain Transliteration Input for Rime | 烏克蘭語拉丁轉寫輸入法 | Українська латинська транслітерація**

---

## Українська

### Про цей проект

Схема введення Rime для набору української кирилиці за допомогою латинської транслітерації.

Введіть `zh` для ж, `sh` для ш, `ja` або `ya` для я тощо.

### Встановлення

1. Скопіюйте `ukrainian.schema.yaml` та `ukrainian.dict.yaml` до теки Rime
2. Додайте `ukrainian` до списку схем у `default.custom.yaml`
3. Перезавантажте Rime

---

## English

### About

A Rime input schema for typing Ukrainian Cyrillic letters using Latin transliteration. Type using familiar Latin letters and get Ukrainian output.

### Input Methods

#### Basic Letters

| Input | Output | Input | Output | Input | Output |
| ----- | ------ | ----- | ------ | ----- | ------ |
| a     | а      | b     | б      | v/w   | в      |
| h     | г      | g     | ґ      | d     | д      |
| e     | е      | z     | з      | y     | и      |
| i     | і      | j     | й      | k     | к      |
| l     | л      | m     | м      | n     | н      |
| o     | о      | p     | п      | r     | р      |
| s     | с      | t     | т      | u     | у      |
| f     | ф      | x     | х      | c     | ц      |

#### Digraphs

| Input   | Output | Input      | Output |
| ------- | ------ | ---------- | ------ |
| zh      | ж      | ch         | ч      |
| sh      | ш      | shch / shh | щ      |
| je / ye | є      | ji / yi    | ї      |
| ju / yu | ю      | ja / ya    | я      |

#### Soft Sign & Apostrophe

| Input | Output | Notes                |
| ----- | ------ | -------------------- |
| \`    | ь      | Soft sign            |
| ~     | Ь      | Capital soft sign    |
| '     | ʼ      | Ukrainian apostrophe |

#### Punctuation

| Input | Output | Notes                          |
| ----- | ------ | ------------------------------ |
| <     | «      | Left guillemet                 |
| >     | »      | Right guillemet                |
| "     | „ / "  | Paired quotes (auto-alternate) |
| $     | ₴      | Hryvnia sign                   |
| #     | №      | Numero sign                    |
| \_    | —      | Em dash                        |

#### Disambiguation

When you need зг instead of ж:

| Input | Output | Notes                |
| ----- | ------ | -------------------- |
| zgh   | зг     | Insert g before h    |
| zhh   | зг     | Add extra h after zh |

---

## 中文

### 關於

中州韻烏克蘭語拉丁轉寫輸入方案。使用 ASCII 拉丁字母輸入烏克蘭語西里爾字母。

### 輸入方式

#### 基本字母

| 輸入 | 輸出 | 輸入 | 輸出 | 輸入 | 輸出 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| a    | а    | b    | б    | v/w  | в    |
| h    | г    | g    | ґ    | d    | д    |
| e    | е    | z    | з    | y    | и    |
| i    | і    | j    | й    | k    | к    |
| l    | л    | m    | м    | n    | н    |
| o    | о    | p    | п    | r    | р    |
| s    | с    | t    | т    | u    | у    |
| f    | ф    | x    | х    | c    | ц    |

#### 複合字母

| 輸入    | 輸出 | 輸入       | 輸出 |
| ------- | ---- | ---------- | ---- |
| zh      | ж    | ch         | ч    |
| sh      | ш    | shch / shh | щ    |
| je / ye | є    | ji / yi    | ї    |
| ju / yu | ю    | ja / ya    | я    |

#### 軟音符與撇號

| 輸入 | 輸出 | 說明         |
| ---- | ---- | ------------ |
| \`   | ь    | 軟音符       |
| ~    | Ь    | 大寫軟音符   |
| '    | ʼ    | 烏克蘭語撇號 |

#### 標點符號

| 輸入 | 輸出  | 說明                       |
| ---- | ----- | -------------------------- |
| <    | «     | 左書名號                   |
| >    | »     | 右書名號                   |
| "    | „ / " | 低/高引號（pair 模式交替） |
| $    | ₴     | 格里夫納符號               |
| #    | №     | 編號符號                   |
| \_   | —     | 破折號                     |

#### 消歧義

當需要輸入 зг 而非 ж 時：

| 輸入 | 輸出 | 說明                           |
| ---- | ---- | ------------------------------ |
| zgh  | зг   | 前置插入 g                     |
| zhh  | зг   | 後置補 h（打完 zh 再補一個 h） |

> 💡 `kh` 自然產生 кг（к+г），因為沒有 kh→х 映射。

### 安裝

1. 將 `ukrainian.schema.yaml` 和 `ukrainian.dict.yaml` 複製到 Rime 用戶目錄
2. 在 `default.custom.yaml` 中添加 `ukrainian` 到方案列表
3. 重新部署 Rime

---

## License

MIT License
