# Noisedash for TOS

Install the package matching your NAS architecture on TOS 7 with Docker Engine. On a trusted network, open the desktop shortcut or visit `http://<NAS IP>:19209`. The first account becomes the administrator. Choose a noise color, adjust the timer and sound controls, and save the mix as a preset. You can also upload your own audio samples.

The SQLite database and uploaded audio are stored under `/Volume<N>/DockerAppData/noisedash/` on the selected NAS volume. Stop Noisedash before backing up the directory. A standard uninstall retains the app data. Select the App Center option to delete data when you intend to erase it. Sign in again after restarting the container. Use a trusted HTTPS reverse proxy for remote access.

[Upstream project](https://github.com/kaythomas0/noisedash) · [Upstream AGPL-3.0 license](https://github.com/kaythomas0/noisedash/blob/v0.8.0/LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在已安装 Docker Engine 的 TOS 7 上选择对应架构的安装包。在可信网络从桌面打开应用，或访问 `http://<NAS IP>:19209`。首次创建的账号为管理员。可在浏览器中选择噪声类型、设置定时器、上传自己的音频并保存混音预设。

数据库和上传的音频保存在所选卷的 `/Volume<N>/DockerAppData/noisedash/` 下。备份前请停止 Noisedash。默认卸载保留应用数据，需要清除数据时在应用中心卸载界面选择同时删除数据。容器重启后请重新登录。远程访问请使用可信的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)
