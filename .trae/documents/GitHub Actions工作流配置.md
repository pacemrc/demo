# GitHub Actions工作流配置计划

## 项目分析
- 这是一个基于Maven的Java Web项目
- 打包方式为war包，最终产物为demo.war
- 构建配置文件为pom.xml

## 工作流配置方案

### 1. 工作流文件位置
- 创建`.github/workflows/build.yml`文件

### 2. 工作流触发条件
- 当向仓库提交代码（push操作）时自动触发

### 3. 环境要求
- 使用Ubuntu最新版本作为运行环境
- 配置Java JDK 8
- 配置Maven并使用阿里云镜像源

### 4. 构建步骤
- 检出代码
- 设置Java环境
- 配置Maven settings.xml使用阿里云镜像源
- 执行Maven构建命令（`mvn clean package`）
- 确保target目录下生成war包

### 5. 错误处理机制
- 构建失败时自动终止工作流
- 提供详细的构建日志

### 6. 产物归档设置
- 将target目录下的war包作为构建产物归档
- 命名归档文件包含提交SHA，便于识别
- 提供可直接下载的链接
- 保留30天

### 7. 工作流配置内容
```yaml
name: Build and Package

on:
  push:
    branches: [ main, master ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Set up JDK 8
      uses: actions/setup-java@v4
      with:
        java-version: '8'
        distribution: 'temurin'
        cache: maven
        
    - name: Configure Maven settings
      run: |
        mkdir -p ~/.m2
        cat > ~/.m2/settings.xml << EOF
        <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
                  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
          <mirrors>
            <mirror>
              <id>aliyunmaven</id>
              <mirrorOf>*</mirrorOf>
              <name>阿里云公共仓库</name>
              <url>https://maven.aliyun.com/repository/public</url>
            </mirror>
          </mirrors>
        </settings>
        EOF
      
    - name: Build with Maven
      run: mvn clean package
      
    - name: Archive build artifacts
      uses: actions/upload-artifact@v4
      with:
        name: demo-war-${{ github.sha }}
        path: target/*.war
        retention-days: 30
```

## 实施步骤
1. 在项目根目录创建`.github/workflows`目录
2. 创建`build.yml`文件并写入上述配置内容
3. 提交并推送配置文件到GitHub仓库

该配置将确保每次代码提交时自动触发构建流程，使用Java 8和阿里云Maven镜像源，生成war包并归档，提供可下载链接。