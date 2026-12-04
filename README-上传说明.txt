知问·迁学｜GitHub Pages 展示网页上传说明

文件夹里的文件
- index.html：网页首页，必须上传到 GitHub 仓库根目录。
- 设计创作说明.pdf：网页中的 PDF 按钮会打开它。
- 演示提问清单.txt：网页中的提问清单按钮会打开它。
- README-上传说明.txt：本上传步骤说明。

上传步骤
1. 登录 GitHub，创建一个新的 Public 仓库，例如 zhiqian-showcase。
2. 打开仓库的 Upload files 页面，把本文件夹里的四个文件都上传到仓库根目录。请打开本文件夹后选择文件；不要把整个文件夹再套一层上传，也不要上传 ZIP。
3. 等文件上传完，点击 Commit changes。
4. 打开仓库 Settings，再点左侧 Pages。
5. 在 Build and deployment 里选择 Deploy from a branch；Branch 选 main，Folder 选 /(root)，点击 Save。
6. 等 Pages 部署完成后，在 Settings → Pages 页面打开显示的网址。网址通常是 https://你的GitHub用户名.github.io/zhiqian-showcase/ 。
7. 用无痕窗口打开网址，检查首页、PDF 按钮和提问清单按钮能否访问，再把这个 https 网址填进报名系统。

请注意
- GitHub 仓库和网页内容会公开。发布前检查不要带入姓名、学校等不想公开的信息。
- 不要上传 API Key、AnythingLLM Developer API Key、.venv、私人课程资料或含密钥的配置文件。
- 这个 GitHub Pages 页面是静态作品展示，不包含在线 AI 问答。现有问答网页依赖本机 Python 服务和 AnythingLLM；静态页面不能替代它们。
- 如果需要评委实际体验 AI 对话，必须另行部署后台和课程知识库，并在服务器安全设置密钥；这不是本文件夹完成的功能。
