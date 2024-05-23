# 作用

- 发布 npm 包到 https://npm.pkg.github.com 上而非官方 npm 库上
- 只有相关仓库或组织权限的成员才能下载该 npm 包，达到私有的目的

# 配置

登录
```shell
npm login --registry=https://npm.pkg.github.com
```
- username 小写
- password 填 [token](https://github.com/ReinerLau/github-guide/wiki/token-%E8%8E%B7%E5%8F%96-github-%E4%BB%93%E5%BA%93%E6%9D%83%E9%99%90)

初始化
```shell
npm init
```
- name 字段格式为`@用户名小写/包名`

指定发布包的注册表
```json
{
  // ...
  "publishConfig": {
    "registry": "https://npm.pkg.github.com"
  },
  // ...
}
```

# 发布

```shell
npm publish
```

# 设置为公共可见

默认为私有

![image](https://github.com/ReinerLau/github-guide/assets/103234074/3e57031b-7854-4d2b-adfe-c44977703fec)
![image](https://github.com/ReinerLau/github-guide/assets/103234074/825ee402-075a-4bad-bbc6-8548f5c7eb6e)

# 下载

```shell
npm install @reinerlau/test@1.0.0 --registry=https://npm.pkg.github.com
```



