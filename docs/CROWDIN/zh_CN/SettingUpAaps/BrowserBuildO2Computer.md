(aaps-ci-option2-computer)=

# 选项 2 · 电脑 – 上传您现有的密钥库

```{note}
在**电脑**（Windows / Mac / Linux）上执行[选项 2](BrowserBuildO2.md)（上传现有的密钥库）。
```

## 1. 下载准备文件

:::{include} BrowserBuildDownloadPrep.md
:::

## 2. 启动本地服务器并上传密钥库

使用电脑（支持 Windows/Mac/Linux）

<!--crowdin: exclude-->
<div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
  <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
    <iframe
      src="https://geo.dailymotion.com/player/x9rdyc6.html?video=x9rdyc6&loop=true&mute=true"
      loading="lazy"
      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      frameborder="0"
      allowfullscreen>
    </iframe>
  </div>
</div>

安装 Simple Web Server<br/><br/> 如果您使用 Windows 或 Mac，可以从 Microsoft Store 或 Mac App Store 安装。如果浏览器询问是否打开应用商店，请允许。<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_store.png)<br/><br/>

Mac 上的示例：

- 获取 → 安装 → 打开<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server.png)<br/><br/>

- 点击 Get Started<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step1.png)<br/><br/>

- 点击 New Server<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step2.png)<br/><br/>

- 在 Folder Path 中，选择 aaps-ci-preparation.html 所在的文件夹，然后点击 Create Server。<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step3.png)<br/><br/>

- 看到这个界面，说明服务器已经启动。<br/><br/> ![simple_http_server](../images/Building-the-App/CI/aaps_ci_simple_http_server_step4.png)<br/><br/>

- 不要关闭 Simple Web Server。请切换到您的浏览器并打开<br/><br/> [http://127.0.0.1:8080/aaps-ci-preparation.html](http://127.0.0.1:8080/aaps-ci-preparation.html)<br/><br/>

- 后续步骤请参考下面的视频，从 2 分 18 秒开始。<br/><br/>
  <!--crowdin: exclude-->
  <div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
    <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
      <iframe
        src="https://geo.dailymotion.com/player/x9rdvt0.html?video=x9rdvt0&startTime=138&loop=true&mute=true"
        loading="lazy"
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
        frameborder="0"
        allowfullscreen>
      </iframe>
    </div>
  </div>

----

**下一步：[第 3 步 – 授权 Google Drive](BrowserBuildGoogleDrive.md) →**
