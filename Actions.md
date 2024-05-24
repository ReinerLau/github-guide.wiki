# 作用
- 执行自定义 CI/CD 流程
- 使用别人写好的流程 

# 使用

在 .github/workflows 文件夹下创建 *.yml 文件

示例
```yml
name: "test"
on: "push"
jobs:
  test_job:
    runs-on: "ubuntu-latest"
    steps:
      - name: print
        run: |
          echo "hello world"
```

