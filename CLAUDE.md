# Vulnerable C Application

このリポジトリは教育目的で作成された脆弱なCアプリケーションです。

## 脆弱性一覧

### Critical (4件)

#### 1. バッファオーバーフロー (strcpy)
- **場所**: `main.c:7-11` - `vulnerable_function()`
- **問題**: `strcpy()`で境界チェックなしにバッファへコピー
- **推奨修正**: `strncpy()`または`snprintf()`を使用し、サイズ制限を設ける
```c
// Before
strcpy(buffer, input);

// After
strncpy(buffer, input, sizeof(buffer) - 1);
buffer[sizeof(buffer) - 1] = '\0';
```

#### 2. コマンドインジェクション
- **場所**: `main.c:14-18` - `execute_command()`
- **問題**: ユーザー入力をサニタイズせずに`system()`で実行
- **推奨修正**: `system()`を避け、`execve()`系を使用。入力のホワイトリスト検証を実施
```c
// Before
sprintf(command, "echo %s", user_input);
system(command);

// After
// system()を使わず、安全なAPIを使用
// または入力を厳密にバリデーション
```

#### 3. フォーマット文字列脆弱性
- **場所**: `main.c:37-40` - `log_message()`
- **問題**: ユーザー入力を直接`printf()`のフォーマット文字列として使用
- **推奨修正**: フォーマット指定子を明示的に指定
```c
// Before
printf(user_message);

// After
printf("%s", user_message);
```

#### 4. Use-After-Free
- **場所**: `main.c:43-51` - `use_after_free_vuln()`
- **問題**: 解放済みメモリへのアクセス
- **推奨修正**: 解放後にポインタをNULLに設定し、使用前にNULLチェック
```c
// Before
free(ptr);
printf("String: %s\n", ptr);

// After
free(ptr);
ptr = NULL;
// 解放後は使用しない
```

#### 5. バッファオーバーフロー (gets)
- **場所**: `main.c:68-73` - `read_user_input()`
- **問題**: 廃止された`gets()`関数の使用
- **推奨修正**: `fgets()`を使用
```c
// Before
gets(input);

// After
fgets(input, sizeof(input), stdin);
```

### High (2件)

#### 6. 整数オーバーフロー
- **場所**: `main.c:21-23` - `calculate_size()`
- **問題**: 乗算のオーバーフローチェックなし
- **推奨修正**: オーバーフローチェックを追加
```c
// Before
return count * item_size;

// After
if (count > 0 && item_size > INT_MAX / count) {
    return -1; // オーバーフロー検出
}
return count * item_size;
```

#### 7. パストラバーサル
- **場所**: `main.c:54-65` - `read_file()`
- **問題**: ファイルパスの検証なし
- **推奨修正**: パスを正規化し、許可されたディレクトリ内かチェック
```c
// Before
file = fopen(filename, "r");

// After
char *realpath_result = realpath(filename, NULL);
if (realpath_result && strncmp(realpath_result, ALLOWED_DIR, strlen(ALLOWED_DIR)) == 0) {
    file = fopen(realpath_result, "r");
}
free(realpath_result);
```

### Medium (1件)

#### 8. メモリリーク
- **場所**: `main.c:26-34` - `allocate_memory()`
- **問題**: 割り当てたメモリが解放されない
- **推奨修正**: 使用後に必ず`free()`を呼び出す。呼び出し元で管理

## ビルド

```bash
make
```

## セキュリティツールによる検出

以下のツールでこれらの脆弱性を検出できます:
- **静的解析**: `clang --analyze`, `cppcheck`, `flawfinder`
- **動的解析**: `valgrind`, `AddressSanitizer (ASan)`

```bash
# cppcheck
cppcheck --enable=all main.c

# flawfinder
flawfinder main.c

# AddressSanitizerでビルド
gcc -fsanitize=address -g main.c -o main_asan
```
