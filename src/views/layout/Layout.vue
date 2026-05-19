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
      <el-aside width="220px">
        <el-menu
          :default-active="activeMenu"
          router
          class="sidebar-menu"
        >
          <el-menu-item index="/home">
            <span class="menu-icon menu-icon--circle"></span>
            <span>首页</span>
          </el-menu-item>

          <el-sub-menu index="clue">
            <template #title>
              <span class="menu-icon menu-icon--circle"></span>
              <span>线索管理</span>
            </template>
            <el-menu-item index="/clue/list">
              <span class="menu-icon menu-icon--dot"></span>
              <span>线索列表</span>
            </el-menu-item>
            <el-menu-item index="/clue/pool">
              <span class="menu-icon menu-icon--dot"></span>
              <span>线索池</span>
            </el-menu-item>
          </el-sub-menu>

          <el-sub-menu index="business">
            <template #title>
              <span class="menu-icon menu-icon--circle"></span>
              <span>商机管理</span>
            </template>
            <el-menu-item index="/business/list">
              <span class="menu-icon menu-icon--dot"></span>
              <span>商机列表</span>
            </el-menu-item>
            <el-menu-item index="/business/pool">
              <span class="menu-icon menu-icon--dot"></span>
              <span>公海池</span>
            </el-menu-item>
          </el-sub-menu>

          <el-menu-item index="/customer">
            <span class="menu-icon menu-icon--circle"></span>
            <span>客户管理</span>
          </el-menu-item>

          <el-sub-menu index="resource">
            <template #title>
              <span class="menu-icon menu-icon--circle"></span>
              <span>资源管理</span>
            </template>
            <el-menu-item index="/resource/course">
              <span class="menu-icon menu-icon--dot"></span>
              <span>课程管理</span>
            </el-menu-item>
            <el-menu-item index="/resource/activity">
              <span class="menu-icon menu-icon--dot"></span>
              <span>活动管理</span>
            </el-menu-item>
          </el-sub-menu>

          <el-sub-menu index="system">
            <template #title>
              <span class="menu-icon menu-icon--circle"></span>
              <span>系统管理</span>
            </template>
            <el-menu-item index="/system/dept">
              <span class="menu-icon menu-icon--dot"></span>
              <span>部门管理</span>
            </el-menu-item>
            <el-menu-item index="/system/role">
              <span class="menu-icon menu-icon--dot"></span>
              <span>角色管理</span>
            </el-menu-item>
            <el-menu-item index="/system/user">
              <span class="menu-icon menu-icon--dot"></span>
              <span>用户管理</span>
            </el-menu-item>
            <el-menu-item index="/system/log">
              <span class="menu-icon menu-icon--dot"></span>
              <span>系统日志</span>
            </el-menu-item>
          </el-sub-menu>
        </el-menu>
      </el-aside>

      <!-- 主要内容区 -->
      <el-main>
        <router-view />
      </el-main>
    </el-container>
  </el-container>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const activeMenu = computed(() => route.path)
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

.sidebar-menu {
  border-right: none;
}

.sidebar-menu :deep(.el-sub-menu__title),
.sidebar-menu :deep(.el-menu-item) {
  background-color: #fff;
}

.sidebar-menu :deep(.el-sub-menu__title:hover),
.sidebar-menu :deep(.el-menu-item:hover) {
  background-color: #ecf5ff !important;
}

.sidebar-menu :deep(.el-sub-menu .el-menu-item.is-active),
.sidebar-menu > .el-menu-item.is-active {
  color: #409eff;
}

.menu-icon {
  display: inline-block;
  margin-right: 8px;
  flex-shrink: 0;
}

.menu-icon--circle {
  width: 8px;
  height: 8px;
  border: 1px solid #666;
  border-radius: 50%;
}

.menu-icon--dot {
  width: 6px;
  height: 6px;
  background-color: #666;
  border-radius: 50%;
}

.el-main {
  background-color: #f5f7fa;
  padding: 20px;
}
</style>