# captcha

Welcome to the captcha wiki!

`captcha` 是一个命令行程序，使用 rust 语言开发，用于生成图像验证码。它将返回一个随机的验证码文本和图像的 base64 格式字符串。

`captcha` is a command-line program developed using the rust language to generate image verification codes. It will return a random verification code text and a base64 format string of the image.

## 使用方法 Usage

 ```shell
 ./captcha [options...]
 ```

 ## 选项 Options

 - `-h, --help` 获取命令和选项的帮助
 - `-t, --text` 设置验证码文本，由数字和大小写字母组成，排除 [01ILOilo]，长度范围为 1 到 10。默认值为随机生成 length 个字符。
 - `-l, --length` 设置验证码文本长度，范围为 1 到 10，默认值为 5。如果设置了 -t 或 --text，此选项将被忽略。
 - `-w, --width` 设置验证码图像宽度，范围为 80 到 320，默认值为 130
 - `-h, --height` 设置验证码图像高度，范围为 30 到 120，默认值为 40
 - `-d, --dark-mode` 设置验证码图像为暗色模式，默认值为 false
 - `-c, --complexity` 设置验证码复杂度，范围为 1 到 10，值越大，验证码越复杂，默认值为 1
 - `-C, --compression` 设置验证码压缩率，范围为 1 到 99，值越大，压缩率越高，默认值为 40

 ## 示例 Example

 ```shell
 ./captcha -l 5 -w 130 -h 40 -d false -c 1 -C 40
 ```
