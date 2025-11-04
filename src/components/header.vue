<template>
    <div class="header">
        <div class="header-left">
            <img class="logo" src="../assets/img/logo.svg" alt="" />
            <div class="web-title">后台管理系统</div>
        </div>
        
        <!-- 顶部菜单 -->
        <div class="header-menu" ref="menuContainerRef">
            <el-menu
                class="top-menu"
                :default-active="onRoutes"
                :background-color="sidebar.bgColor"
                :text-color="sidebar.textColor"
                :active-text-color="'#409eff'"
                mode="horizontal"
                router
                @select="handleMenuSelect"
            >
                <template v-for="item in menuData" :key="item.index">
                    <template v-if="item.children">
                        <el-sub-menu :index="item.index" v-permiss="item.id">
                            <template #title>
                                <el-icon>
                                    <component :is="item.icon"></component>
                                </el-icon>
                                <span>{{ item.title }}</span>
                            </template>
                            <template v-for="subItem in item.children" :key="subItem.index">
                                <el-sub-menu
                                    v-if="subItem.children"
                                    :index="subItem.index"
                                    v-permiss="item.id"
                                >
                                    <template #title>{{ subItem.title }}</template>
                                    <el-menu-item
                                        v-for="(threeItem, i) in subItem.children"
                                        :key="i"
                                        :index="threeItem.index"
                                    >
                                        {{ threeItem.title }}
                                    </el-menu-item>
                                </el-sub-menu>
                                <el-menu-item v-else :index="subItem.index" v-permiss="item.id">
                                    {{ subItem.title }}
                                </el-menu-item>
                            </template>
                        </el-sub-menu>
                    </template>
                    <template v-else>
                        <el-menu-item :index="item.index" :key="item.index" v-permiss="item.id">
                            <el-icon>
                                <component :is="item.icon"></component>
                            </el-icon>
                            <template #title>{{ item.title }}</template>
                        </el-menu-item>
                    </template>
                </template>
                
                <!-- 更多菜单下拉 -->
                <el-sub-menu v-if="showMoreMenu" index="more" class="more-menu">
                    <template #title>
                        <el-icon><MoreFilled /></el-icon>
                        <span>更多</span>
                    </template>
                    <el-menu-item
                        v-for="item in hiddenMenuItems"
                        :key="item.index"
                        :index="item.index"
                    >
                        {{ item.title }}
                    </el-menu-item>
                </el-sub-menu>
            </el-menu>
        </div>
        
        <div class="header-right">
            <div class="header-user-con">
                <div class="btn-icon" @click="router.push('/theme')">
                    <el-tooltip effect="dark" content="设置主题" placement="bottom">
                        <i class="el-icon-lx-skin"></i>
                    </el-tooltip>
                </div>
                <div class="btn-icon" @click="router.push('/ucenter')">
                    <el-tooltip
                        effect="dark"
                        :content="message ? `有${message}条未读消息` : `消息中心`"
                        placement="bottom"
                    >
                        <i class="el-icon-lx-notice"></i>
                    </el-tooltip>
                    <span class="btn-bell-badge" v-if="message"></span>
                </div>
                <div class="btn-icon" @click="setFullScreen">
                    <el-tooltip effect="dark" content="全屏" placement="bottom">
                        <i class="el-icon-lx-full"></i>
                    </el-tooltip>
                </div>
                <!-- 用户头像 -->
                <el-avatar class="user-avator" :size="30" :src="imgurl" />
                <!-- 用户名下拉菜单 -->
                <el-dropdown class="user-name" trigger="click" @command="handleCommand">
                    <span class="el-dropdown-link">
                        {{ username }}
                        <el-icon class="el-icon--right">
                            <ArrowDown />
                        </el-icon>
                    </span>
                    <template #dropdown>
                        <el-dropdown-menu>
                            <a href="https://github.com/lin-xin/vue-manage-system" target="_blank">
                                <el-dropdown-item>项目仓库</el-dropdown-item>
                            </a>
                            <a href="https://lin-xin.gitee.io/example/vuems-doc/" target="_blank">
                                <el-dropdown-item>官方文档</el-dropdown-item>
                            </a>
                            <el-dropdown-item command="user">个人中心</el-dropdown-item>
                            <el-dropdown-item divided command="loginout">退出登录</el-dropdown-item>
                        </el-dropdown-menu>
                    </template>
                </el-dropdown>
            </div>
        </div>
    </div>
</template>
<script setup lang="ts">
import { onMounted, computed, ref, watch } from 'vue';
import { useSidebarStore } from '../store/sidebar';
import { useRouter } from 'vue-router';
import { useRoute } from 'vue-router';
import { menuData } from '@/components/menu';
import imgurl from '../assets/img/img.jpg';
import { MoreFilled, ArrowDown } from '@element-plus/icons-vue';

const username: string | null = localStorage.getItem('vuems_name');
const message: number = 2;
const menuContainerRef = ref<HTMLElement | null>(null);
const menuItemsRef = ref<HTMLElement[]>([]);
const showMoreMenu = ref(false);
const hiddenMenuItems = ref<any[]>([]);
const moreMenuWidth = ref(80);

const sidebar = useSidebarStore();
const router = useRouter();
const route = useRoute();

const onRoutes = computed(() => {
    return route.path;
});

// 监听菜单选择
const handleMenuSelect = (key: string, keyPath: string[]) => {
    console.log('菜单选择:', key, keyPath);
};

// 检查菜单是否溢出
const checkMenuOverflow = () => {
    if (!menuContainerRef.value) return;
    
    const containerWidth = menuContainerRef.value.clientWidth;
    const menuItems = menuContainerRef.value.querySelectorAll('.el-menu-item, .el-sub-menu');
    
    menuItemsRef.value = Array.from(menuItems) as HTMLElement[];
    
    let totalWidth = 0;
    let visibleItemsCount = 0;
    
    // 计算可见菜单项数量
    for (let i = 0; i < menuItems.length; i++) {
        const itemWidth = menuItems[i].offsetWidth;
        if (totalWidth + itemWidth + moreMenuWidth.value <= containerWidth) {
            totalWidth += itemWidth;
            visibleItemsCount++;
        } else {
            break;
        }
    }
    
    // 显示/隐藏更多菜单
    if (visibleItemsCount < menuItems.length) {
        showMoreMenu.value = true;
        hiddenMenuItems.value = menuData.slice(visibleItemsCount - (showMoreMenu.value ? 1 : 0));
    } else {
        showMoreMenu.value = false;
        hiddenMenuItems.value = [];
    }
};

// 监听窗口大小变化
onMounted(() => {
    checkMenuOverflow();
    window.addEventListener('resize', checkMenuOverflow);
});

// 清理事件监听
window.addEventListener('beforeunload', () => {
    window.removeEventListener('resize', checkMenuOverflow);
});

// 用户名下拉菜单选择事件
const handleCommand = (command: string) => {
    if (command == 'loginout') {
        localStorage.removeItem('vuems_name');
        router.push('/login');
    } else if (command == 'user') {
        router.push('/ucenter');
    }
};

const setFullScreen = () => {
    if (document.fullscreenElement) {
        document.exitFullscreen();
    } else {
        document.body.requestFullscreen.call(document.body);
    }
};
</script>
<style scoped>
.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-sizing: border-box;
    width: 100%;
    height: 70px;
    color: var(--header-text-color);
    background-color: var(--header-bg-color);
    border-bottom: 1px solid #ddd;
    position: relative;
}

.header-left {
    display: flex;
    align-items: center;
    padding-left: 20px;
    height: 100%;
    flex-shrink: 0;
}

.logo {
    width: 35px;
}

.web-title {
    margin: 0 40px 0 10px;
    font-size: 22px;
}

/* 顶部菜单样式 */
.header-menu {
    flex: 1;
    margin: 0 20px;
    overflow: hidden;
    height: 100%;
}

.top-menu {
    border-bottom: none;
    background-color: transparent;
    height: 100%;
}

.top-menu .el-menu-item,
.top-menu .el-sub-menu__title {
    height: 70px;
    line-height: 70px;
    padding: 0 20px;
    background-color: transparent;
    color: var(--header-text-color);
}

.top-menu .el-menu-item:hover,
.top-menu .el-sub-menu__title:hover {
    background-color: rgba(255, 255, 255, 0.1);
}

.top-menu .el-menu-item.is-active,
.top-menu .el-sub-menu.is-active > .el-sub-menu__title {
    background-color: rgba(255, 255, 255, 0.2);
    color: #409eff;
}

/* 更多菜单样式 */
.more-menu {
    position: absolute;
    right: 200px;
    top: 0;
    background-color: var(--header-bg-color);
}

/* 子菜单样式 */
.top-menu .el-sub-menu .el-menu {
    background-color: var(--header-bg-color);
}

.top-menu .el-sub-menu .el-menu-item {
    height: 40px;
    line-height: 40px;
    padding: 0 20px 0 40px;
}

.top-menu .el-sub-menu .el-sub-menu .el-menu-item {
    padding-left: 60px;
}

.header-right {
    float: right;
    padding-right: 20px;
    flex-shrink: 0;
}

.header-user-con {
    display: flex;
    height: 70px;
    align-items: center;
}

.btn-fullscreen {
    transform: rotate(45deg);
    margin-right: 5px;
    font-size: 24px;
}

.btn-icon {
    position: relative;
    width: 30px;
    height: 30px;
    text-align: center;
    cursor: pointer;
    display: flex;
    align-items: center;
    color: var(--header-text-color);
    margin: 0 5px;
    font-size: 20px;
}

.btn-bell-badge {
    position: absolute;
    right: 4px;
    top: 0px;
    width: 8px;
    height: 8px;
    border-radius: 4px;
    background: #f56c6c;
    color: var(--header-text-color);
}

.user-avator {
    margin: 0 10px 0 20px;
}

.el-dropdown-link {
    color: var(--header-text-color);
    cursor: pointer;
    display: flex;
    align-items: center;
}

.el-dropdown-menu__item {
    text-align: center;
}
</style>
