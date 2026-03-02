# 构建中文简体语言包 VSIX

## 前置要求

1. 安装 Node.js 和 npm
2. 安装 VS Code Extension Manager (`@vscode/vsce`)

## 构建步骤

### 方法一：使用命令行（推荐）

```bash
# 1. 进入中文简体语言包目录
cd i18n/vscode-language-pack-zh-hans

# 2. 复制 LICENSE.md 文件（如果还没有）
cp ../../LICENSE.md .

# 3. 安装依赖（如果需要）
npm install

# 4. 打包 VSIX
npx @vscode/vsce package -o vscode-language-pack-zh-hans-v1.108.0.vsix
```

### 方法二：使用构建脚本

运行项目根目录下的构建脚本：

```bash
./build-zh-hans.sh
```

## 输出

构建完成后，VSIX 文件将生成在 `i18n/vscode-language-pack-zh-hans/` 目录下，文件名格式为：
`vscode-language-pack-zh-hans-v{version}.vsix`

## 安装 VSIX

构建完成后，可以通过以下方式安装：

1. **命令行安装**：
   ```bash
   code --install-extension vscode-language-pack-zh-hans-v1.108.0.vsix
   ```

2. **VS Code 界面安装**：
   - 打开 VS Code
   - 按 `Ctrl+Shift+P` (Windows/Linux) 或 `Cmd+Shift+P` (Mac)
   - 输入 "Extensions: Install from VSIX..."
   - 选择生成的 VSIX 文件

## 注意事项

- 确保 `package.json` 中的版本号正确
- 确保所有翻译文件都在 `translations/` 目录下
- `.vscodeignore` 文件会排除不需要的文件（如 `.vscode/`, `node_modules/` 等）
- 如果修改了翻译文件，需要重新打包才能生效
