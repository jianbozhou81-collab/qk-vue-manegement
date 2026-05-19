<template>
  <el-container class="layout-container">
    <!-- 头部 -->
    <el-header height="60px">
      <div class="header-left">
        <img src="/src/assets/logo.png" width="45px"><span class="system-title">轻客管家</span>
      </div>
      <div class="header-right">
        <el-avatar :size="30" src="https://java-ai.oss-cn-beijing.aliyuncs.com/2025/01/1d18e635-0d0a-4950-aef2-3fb97e23ac00.png" />
        <span class="username">张三</span> <span style="color: #fff;">|</span>
        <el-link type="primary" class="logout" underline="never"><el-icon><SwitchButton /></el-icon> &nbsp;退出登录</el-link>
      </div>
    </el-header>
    
    <el-container>
      <!-- 侧边栏 -->
      <el-aside width="200px">
        菜单栏
      </el-aside>

      <!-- 主要内容区 -->
      <el-main>
        
      </el-main>
    </el-container>
  </el-container>
</template>

<script setup>

</script>

<style scoped>
.layout-container {
  height: 100vh;
}

.el-header {
  background: linear-gradient(90deg, #1890ff 0%, #36cfc9 100%);
  border-bottom: 1px solid #dcdfe6;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
}

.system-title {
  font-family: 华文隶书;
  font-size: 40px;
  margin: 0;
  color: #fff;  /* 由于背景色变深，文字改为白色 */
}

.username {
  font-size: 16px;
  color: #fff;  /* 用户名也改为白色 */
}

.logout {
  font-size: 16px;
  color: #fff !important;  /* 退出登录链接也改为白色 */
}

.header-right {
  display: flex;
  align-items: center;
  gap: 15px;
}

.username {
  font-size: 16px;
}

.logout {
  font-size: 16px;
}

.el-aside {
  background-color: #fff;
  border-right: 1px solid #dcdfe6;
}

.el-menu {
  border-right: none;
}

.el-main {
  background-color: #f5f7fa;
  padding: 20px;
}
</style>