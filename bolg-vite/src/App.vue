<template>
  <div class="blog-container">
    <div class="header">
      <h1>📝 个人博客系统</h1>
      <div v-if="!isLogin">
        <button @click="openLogin" class="btn btn-login">登录</button>
        <button @click="openRegister" class="btn btn-register">注册</button>
      </div>
      <div v-else class="user-box">
        欢迎：{{ userInfo.username }}
        <button @click="logout" class="btn btn-logout">退出登录</button>
      </div>
    </div>

    <div v-if="isLogin" class="action-buttons">
      <button @click="openPublishModal" class="btn btn-publish">📝 发布文章</button>
      <button @click="openListModal" class="btn btn-view">📖 查看文章</button>
    </div>

    <!-- 登录弹窗 -->
    <div v-if="showLoginModal" class="modal">
      <div class="modal-content">
        <h3>用户登录</h3>
        <input v-model="loginForm.username" placeholder="用户名" class="input" />
        <input v-model="loginForm.password" placeholder="密码" type="password" class="input" />
        <div class="btn-group">
          <button @click="login" class="btn btn-confirm">确认登录</button>
          <button @click="closeModal" class="btn btn-cancel">取消</button>
        </div>
      </div>
    </div>

    <!-- 注册弹窗 -->
    <div v-if="showRegisterModal" class="modal">
      <div class="modal-content">
        <h3>用户注册</h3>
        <input v-model="registerForm.username" placeholder="用户名" class="input" />
        <input v-model="registerForm.password" placeholder="密码" type="password" class="input" />
        <div class="btn-group">
          <button @click="register" class="btn btn-confirm">确认注册</button>
          <button @click="closeModal" class="btn btn-cancel">取消</button>
        </div>
      </div>
    </div>

    <!-- 发布文章弹窗 -->
    <div v-if="showPublishModal" class="modal">
      <div class="modal-content">
        <h3>发布新文章</h3>
        <input v-model="publishForm.title" placeholder="文章标题" class="input" />
        <textarea v-model="publishForm.content" placeholder="文章内容" rows="5" class="input"></textarea>
        <div class="btn-group">
          <button @click="publishArticle" class="btn btn-confirm">确认发布</button>
          <button @click="closePublishModal" class="btn btn-cancel">取消</button>
        </div>
      </div>
    </div>

    <!-- 文章列表弹窗（水平排列） -->
    <div v-if="showListModal" class="modal">
      <div class="modal-content list-modal-content">
        <h3>文章列表</h3>
        <div v-if="list.length === 0" class="empty">暂无文章</div>
        <div v-for="item in list" :key="item.id" class="article-item-horizontal">
          <div class="article-info" @click="viewArticleDetail(item)">
            <span class="article-date">{{ formatDate(item.createTime) }}</span>
            <span class="article-title">{{ item.title }}</span>
          </div>
          <button @click="deleteArticle(item.id)" class="btn btn-del">删除</button>
        </div>
        <div class="btn-group" style="margin-top: 20px;">
          <button @click="closeListModal" class="btn btn-cancel">关闭</button>
        </div>
      </div>
    </div>

    <!-- 文章详情弹窗 -->
    <div v-if="showDetailModal" class="modal">
      <div class="modal-content detail-modal-content">
        <h3>{{ currentArticle.title }}</h3>
        <div class="detail-date">发布于：{{ formatDate(currentArticle.createTime) }}</div>
        <div class="detail-content">{{ currentArticle.content }}</div>
        <div class="btn-group" style="margin-top: 20px;">
          <button @click="closeDetailModal" class="btn btn-cancel">关闭</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const isLogin = ref(false)
const userInfo = ref({})
const showLoginModal = ref(false)
const showRegisterModal = ref(false)
const loginForm = ref({ username: '', password: '' })
const registerForm = ref({ username: '', password: '' })
const list = ref([])

const showPublishModal = ref(false)
const publishForm = ref({ title: '', content: '' })

const showListModal = ref(false)
const showDetailModal = ref(false)
const currentArticle = ref({})

onMounted(() => {
  const user = localStorage.getItem('loginUser')
  if (user) {
    isLogin.value = true
    userInfo.value = JSON.parse(user)
    getList()
  }
})

const getList = async () => {
  try {
    const res = await axios.get('http://localhost:8080/article/list')
    if (res.data.code === 200) {
      list.value = res.data.data.records || []
    } else {
      console.error('获取列表失败', res.data.message)
    }
  } catch (error) {
    console.error('网络错误', error)
  }
}

const deleteArticle = async (id) => {
  if (!confirm('确定要删除这篇文章吗？')) return
  try {
    const res = await axios.delete(`http://localhost:8080/article/delete/${id}`)
    if (res.data.code === 200) {
      alert(res.data.message || '删除成功！')
      getList()
    } else {
      alert(res.data.message || '删除失败')
    }
  } catch (error) {
    alert('网络异常，删除失败')
  }
}

const openLogin = () => {
  showLoginModal.value = true
  showRegisterModal.value = false
}
const openRegister = () => {
  showRegisterModal.value = true
  showLoginModal.value = false
}
const closeModal = () => {
  showLoginModal.value = false
  showRegisterModal.value = false
}

const openPublishModal = () => {
  showPublishModal.value = true
}
const closePublishModal = () => {
  showPublishModal.value = false
  publishForm.value = { title: '', content: '' }
}

const openListModal = () => {
  showListModal.value = true
  getList()
}
const closeListModal = () => {
  showListModal.value = false
}

const viewArticleDetail = (article) => {
  currentArticle.value = article
  showDetailModal.value = true
}
const closeDetailModal = () => {
  showDetailModal.value = false
  currentArticle.value = {}
}

const formatDate = (dateStr) => {
  if (!dateStr) return '未知日期'
  const date = new Date(dateStr)
  return `${date.getFullYear()}-${(date.getMonth()+1).toString().padStart(2,'0')}-${date.getDate().toString().padStart(2,'0')}`
}

const login = async () => {
  if (!loginForm.value.username || !loginForm.value.password) {
    alert('账号密码不能为空！')
    return
  }
  try {
    const res = await axios.post('http://localhost:8080/user/login', loginForm.value)
    if (res.data.code === 200) {
      const user = res.data.data
      isLogin.value = true
      userInfo.value = user
      localStorage.setItem('loginUser', JSON.stringify(user))
      closeModal()
      getList()
      alert(res.data.message || '登录成功')
    } else {
      alert(res.data.message || '登录失败')
    }
  } catch (e) {
    alert('网络异常，登录失败')
  }
}

const register = async () => {
  if (!registerForm.value.username || !registerForm.value.password) {
    alert('账号密码不能为空！')
    return
  }
  try {
    const res = await axios.post('http://localhost:8080/user/register', registerForm.value)
    if (res.data.code === 200) {
      alert(res.data.message || '注册成功！请登录')
      closeModal()
    } else {
      alert(res.data.message || '注册失败')
    }
  } catch (error) {
    alert('注册失败')
  }
}

const logout = () => {
  isLogin.value = false
  userInfo.value = {}
  localStorage.removeItem('loginUser')
  closeListModal()
  alert('已退出登录')
}

const publishArticle = async () => {
  if (!publishForm.value.title || !publishForm.value.content) {
    alert('标题和内容不能为空')
    return
  }
  try {
    const res = await axios.post('http://localhost:8080/article/add', {
      title: publishForm.value.title,
      content: publishForm.value.content
    })
    if (res.data.code === 200) {
      alert(res.data.message || '发布成功')
      closePublishModal()
      getList()
    } else {
      alert(res.data.message || '发布失败')
    }
  } catch (error) {
    alert('网络异常，发布失败')
  }
}
</script>

<style scoped>
.blog-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial;
}
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 15px;
  border-bottom: 1px solid #eee;
  margin-bottom: 20px;
}
.action-buttons {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin: 20px 0;
}
.btn {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
.btn-login { background: #42b983; color: #fff; }
.btn-register { background: #6b7280; color: #fff; }
.btn-logout { background: #f56c6c; color: #fff; }
.btn-publish { background: #42b983; color: #fff; }
.btn-view { background: #3498db; color: #fff; }
.btn-del { background: #ff4d4f; color: #fff; }
.btn-confirm { background: #42b983; color: #fff; }
.btn-cancel { background: #ccc; }

.input {
  width: 100%;
  padding: 10px;
  margin: 8px 0;
  border: 1px solid #ddd;
  border-radius: 4px;
  box-sizing: border-box;
}
textarea.input {
  resize: vertical;
  max-width: 100%;
}

.list-modal-content {
  width: 700px;
  max-width: 90vw;
  max-height: 80vh;
  overflow-y: auto;
}
.article-item-horizontal {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 0;
  border-bottom: 1px solid #eee;
}
.article-info {
  flex: 1;
  display: flex;
  gap: 20px;
  cursor: pointer;
}
.article-date {
  color: #666;
  font-size: 14px;
  min-width: 100px;
}
.article-title {
  font-weight: 500;
  color: #333;
}
.empty {
  color: #999;
  text-align: center;
  padding: 20px;
}

.detail-modal-content {
  width: 500px;
  max-width: 90vw;
}
.detail-date {
  color: #666;
  font-size: 14px;
  margin: 10px 0;
  padding-bottom: 10px;
  border-bottom: 1px solid #eee;
}
.detail-content {
  white-space: pre-wrap;
  line-height: 1.6;
  max-height: 60vh;
  overflow-y: auto;
}

.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}
.modal-content {
  background: #fff;
  padding: 30px;
  border-radius: 8px;
}
.btn-group {
  display: flex;
  gap: 10px;
  margin-top: 15px;
}
</style>