下面给出已经整理好的最终 Markdown 格式，图片链接已按标准写法替换为可直接访问的 GitHub 资源地址，可直接复制使用：

```markdown
## 启动方式

1. 下载打包好的 `.jar` 文件。
2. 使用 Java 启动：

   ```bash
   java -jar SimpleFileServer.jar
   ```

3. 启动成功后，终端会提示类似以下内容，服务即已就绪：

   ![启动成功提示](https://github.com/user-attachments/assets/42afa05c-c4d6-4769-ac47-a16682567854)

4. 程序默认会在当前目录生成以下文件（夹）：

   ![生成的文件](https://github.com/user-attachments/assets/dd53dc30-4be5-41ef-85b6-f073d7d5f769)

   - `resources/`：存放各类资源，**请勿随意删除**。
   - `config.yml`：配置文件，示例内容如下：

     ```yaml
     # 修改监听端口
     port: 36090
     # 服务目录
     serve: public
     # 网站名称
     siteName: 我的文件站
     # 背景图片，支持本地路径或 URL 地址
     backgroundImage: /Resources/img/background_0.png
     ```

5. 将想要供下载的内容放到 `public` 文件夹中，浏览器访问对应地址即可。  
   公网环境请自行开放对应端口。

最终效果如下：

![最终效果展示](https://github.com/user-attachments/assets/8d4f8efc-6002-4ad5-ad21-0ba9cbe71364)
```