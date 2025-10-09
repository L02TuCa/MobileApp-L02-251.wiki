# BK_SHARING

**Slogan:** [Lướt một lần, học vạn môn]

---

## 🚀 Links
- [Repository](https://github.com/[your-username]/[project-name])
- [Documentation Home](Home)
- [Getting Started](Getting-Started)
- [Contributing Guidelines](Contributing-Guide)

---

## 🎯 Mục tiêu

### Vấn đề cần giải quyết
Sinh viên thường gặp khó khăn trong việc tiếp cận các nguồn tài liệu, đề thi, bài tập một cách có hệ thống và đáng tin cậy. Việc học tập thường bị cô lập, thiếu tính cộng đồng và hỗ trợ, dẫn đến
- **Thiếu tài nguyên:** Không có đủ bộ đề thi, bài tập mẫu từ các năm trước để ôn luyện.
- **Thông tin rời rạc:** Tài liệu bị phân tán trên nhiều nền tảng (Facebook, Zalo, diễn đàn) khó kiểm soát.
- **Chất lượng không đảm bảo:** Khó xác minh tính chính xác và độ tin cậy của tài liệu được chia sẻ.
- **Học tập "mỗi người một kiểu":** Thiếu một không gian để sinh viên có thể cùng nhau hợp tác, đóng góp và xây dựng một kho tri thức chung.

### Giải Pháp :
**BK_SHARING** là một nền tảng tập trung và cộng đồng tin cậy, nơi sinh viên có thể dễ dàng chia sẻ, khám phá và đóng góp vào kho tài liệu, đề thi, bài giảng được kiểm chứng bởi chính cộng đồng. Nhiệm vụ của ứng dụng là xây dựng một hệ sinh thái học tập hợp tác, nơi mọi tài liệu và đề thi đều được chia sẻ, đánh giá và kiểm chứng bởi chính cộng đồng sinh viên, giúp mọi người cùng nhau học tập thông minh hơn và đạt kết quả cao hơn.

---

## 🎯 Mục tiêu dự án

### Mục tiêu chính
- **Mục tiêu 1:** Xây dựng một nền tảng cho phép sinh viên đăng tải, tìm kiếm và chia sẻ tài liệu học tập (đề thi, bài giảng, bài tập) một cách dễ dàng và nhanh chóng.
- **Mục tiêu 2:** Tạo ra một hệ thống đánh giá, bình luận và xác thực thông tin do cộng đồng đóng góp, giúp nâng cao độ tin cậy của tài liệu.
- **Mục tiêu 3:** Đảm bảo tính bảo mật và quyền riêng tư cho người dùng, cho phép ẩn danh khi chia sẻ và kiểm soát thông tin cá nhân.

### Secondary Goals (The "Nice-to-Haves")
- **Mục tiêu 1:** Hệ thống tự động và cộng đồng cùng kiểm duyệt để đảm bảo nội dung sạch, chất lượng.
- **Mục tiêu 2:** Người dùng có thể lưu tài liệu yêu thích vào "kho cá nhân" để truy cập nhanh sau này.
- **Mục tiêu 3:** Tìm kiếm dễ dàng theo từ khóa, tên môn học, mã lớp, hoặc giảng viên.
- **Mục tiêu 4:** Hệ thống tự động gợi ý các tài liệu phù hợp dựa trên môn học và lịch sử tìm kiếm của người dùng.
- **Mục tiêu 5:** Lọc kết quả theo loại tài liệu (đề thi, slide, bài tập), năm học, hoặc xếp hạng từ cộng đồng.

---

## 🤝 How to Get Involved

1. **Report a Bug:** Open an issue using the [Bug Report template](https://github.com/[your-username]/[project-name]/issues/new?assignees=&labels=bug&template=bug_report.md)
2. **Request a Feature:** Suggest a new idea using the [Feature Request template](https://github.com/[your-username]/[project-name]/issues/new?assignees=&labels=enhancement&template=feature_request.md)
3. **Contribute Code:** Check out our [Contributing Guide](Contributing-Guide) to get started with your first pull request
4. **Improve Docs:** Help us make this wiki and the README.md better!

---

## 📜 License

This project is licensed under the [License Name] License - see the [LICENSE](https://github.com/[your-username]/[project-name]/blob/main/LICENSE) file for details.

---

*This overview was last updated on [Date].*# markdown wiki template

This is a template to be cloned to quickly set up a repository for keeping documentation in [Markdown](https://en.wikipedia.org/wiki/Markdown).

Specifically, it arranges how image files are handled.

Additionally, it provides some handy settings for VS Code users.

You may remove `.markdown-wiki-template` directory if you don't need this documentation.

**Table of content:**

- [Prerequisites](#prerequisites)
- [Get started](#get-started)
- [Images](#images)
  - [`.images` directory](#images-directory)
  - [`pre-commit` hook](#pre-commit-hook)
- [markdownlint](#markdownlint)
- [VS Code](#vs-code)
  - [VS Code internal settings](#vs-code-internal-settings)
  - ["Paste Image" extenstion](#paste-image-extenstion)
  - ["Markdown All in One" extension](#markdown-all-in-one-extension)
  - ["markdownlint" extension](#markdownlint-extension)

## Prerequisites

- OS: GNU Linux / Mac (though it's not tested for Mac yet - it _**should**_ work there)
- `git` available on `$PATH`

## Get started

Download this repository to your local machine:

```shell
git clone https://github.com/vsudakov/markdown-wiki-template.git
```

## Images

### `.images` directory

Keep all images in `.images` directory of the project root. This allows moving markdown documents across any subdirectories without the need to update links to images.

Regardless of where the markdown page is placed within the repository, all image links are related to the project root as below:

```markdown
![img](/.images/sample-image.png)
```

![img](/.images/sample-image.png)

### `pre-commit` hook

`pre-commit` hook automatically detects the image files that are not referenced anywhere within the repository anymore and removes them.

To enable this `pre-commit` hook - run the following command within the project root directory:

```shell
chmod 755 .images/untrack-unused-images.sh; \
ln --symbolic ../../.images/untrack-unused-images.sh .git/hooks/pre-commit
```

## markdownlint

- usage of style checker ([like this](https://github.com/DavidAnson/markdownlint)) which detects styling issues - is highly-appreciated

## VS Code

For [VS Code](https://code.visualstudio.com/) plenty of settings and extensions are available to simplify work with Markdown. The below is the list of the selected settings/extensions.

EXTENSIONS ARE NOT INSTALLED AUTOMATICALLY - each extension needs to be installed individually. But the configuration for each extension is applied automatically.

Proposed VS Code **workspace** settings are located in [/.vscode/settings.json](/.vscode/settings.json). These settings include both vs-code-internal and extenstion-specific settings.

You may remove [/.vscode/](/.vscode/) directory if you don't use VS Code.

### VS Code internal settings

- auto-save files [/.vscode/settings.json#L9-L10](/.vscode/settings.json#L9-L10)
- render new-lines on Markdown Preview (as github does) [/.vscode/settings.json#L12-L13](/.vscode/settings.json#L12-L13)

### "Paste Image" extenstion

home page: [https://marketplace.visualstudio.com/items?itemName=mushan.vscode-paste-image](https://marketplace.visualstudio.com/items?itemName=mushan.vscode-paste-image)

installation from command palette (`Ctrl + P`): `ext install mushan.vscode-paste-image`

allows pasting images from the clipboard directly into Markdown document by pressing `Ctrl + Alt + V` (by default).

Every image is automatically saved in `/.images/` directory using an automatically-generated name and the project-root-related-link to that is pasted in the current markdown document.

Preferences for this extension: [/.vscode/settings.json#L17-L31](/.vscode/settings.json#L17-L31)

### "Markdown All in One" extension

home page: [https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)

installation from command palette (`Ctrl + P`): `ext install yzhang.markdown-all-in-one`

among those numerous features what this extension provides - there is one extra useful to generate/update a table of content.

Preferences for this extension: [/.vscode/settings.json#L35-L40](/.vscode/settings.json#L35-L40)

### "markdownlint" extension

home page: [https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)

installation from command palette (`Ctrl + P`): `ext install DavidAnson.vscode-markdownlint`

aforementioned [markdownlint style checker](#markdownlint) is available as [a plugin for VS Code](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint).