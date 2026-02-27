<template>
  <v-app>
    <v-main class="bg-grey-lighten-5">
      <v-container class="fill-height" fluid>
        <v-row align="center" justify="center">
          <v-col cols="12" sm="8" md="6" lg="4">

            <v-card border flat class="rounded-xl pa-8 bg-white">

              <div class="text-center mb-8">
                <h2 class="text-h4 font-weight-black text-grey-darken-4 mb-2">
                  {{ isLogin ? 'Sign In' : 'Join Us' }}
                </h2>
                <p class="text-body-2 text-grey-lighten-1">
                  {{ isLogin ? 'เข้าสู่ระบบเพื่อจัดการข้อมูลของคุณ' : 'ลงทะเบียนเพื่อเริ่มต้นใช้งานระบบ' }}
                </p>
              </div>

              <v-window v-model="step">
                <v-window-item :value="1">
                  <v-form ref="loginForm" @submit.prevent="handleLogin">
                    <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-1">Email Address</v-label>
                    <v-text-field 
                        v-model="loginData.email" 
                        placeholder="name@company.com"
                        variant="underlined" 
                        color="grey-darken-4"
                        class="mb-4"
                    ></v-text-field>

                    <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-1">Password</v-label>
                    <v-text-field 
                        v-model="loginData.password" 
                        placeholder="••••••••"
                        variant="underlined" 
                        :type="showPass ? 'text' : 'password'"
                        :append-inner-icon="showPass ? 'mdi-eye-outline' : 'mdi-eye-off-outline'"
                        @click:append-inner="showPass = !showPass" 
                        color="grey-darken-4"
                        class="mb-6"
                    ></v-text-field>

                    <v-btn 
                        block 
                        color="grey-darken-4" 
                        size="x-large" 
                        class="rounded-lg font-weight-bold text-none" 
                        flat
                        type="submit" 
                        :loading="loading"
                    >
                      Sign In
                    </v-btn>

                    <div class="text-center mt-8">
                      <span class="text-body-2 text-grey">Don't have an account? </span>
                      <v-btn variant="text" class="text-none font-weight-black pa-0 ml-1" color="grey-darken-4" @click="step = 2">
                        Create Account
                      </v-btn>
                    </div>
                  </v-form>
                </v-window-item>

                <v-window-item :value="2">
                  <v-form ref="registerForm" @submit.prevent="handleRegister">
                    
                    <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-1">Email Address</v-label>
                    <v-text-field 
                        v-model="regData.email" 
                        variant="underlined" 
                        color="grey-darken-4"
                        placeholder="name@company.com"
                        class="mb-2"
                    ></v-text-field>

                    <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-1">Password</v-label>
                    <v-text-field 
                        v-model="regData.password" 
                        variant="underlined" 
                        type="password"
                        color="grey-darken-4"
                        placeholder="Create a strong password"
                        class="mb-2"
                    ></v-text-field>

                    <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-1">Full Name (Thai)</v-label>
                    <v-text-field 
                        v-model="regData.name_th" 
                        variant="underlined" 
                        color="grey-darken-4"
                        placeholder="ชื่อ-นามสกุล"
                        class="mb-2"
                    ></v-text-field>

                    <v-row dense>
                      <v-col cols="12" sm="6">
                        <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-1">Department</v-label>
                        <v-select 
                            v-model="regData.department_id" 
                            :items="data_departments" 
                            item-title="name_th"
                            item-value="id" 
                            variant="underlined"
                            color="grey-darken-4"
                            :loading="loadingData"
                        ></v-select>
                      </v-col>
                      <v-col cols="12" sm="6">
                        <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-1">Org Group</v-label>
                        <v-select 
                            v-model="regData.org_group_id" 
                            :items="org_groups" 
                            item-title="name_th" 
                            item-value="id"
                            variant="underlined" 
                            color="grey-darken-4"
                            :loading="loadingData"
                        ></v-select>
                      </v-col>
                    </v-row>
                    
                    <v-btn 
                        block 
                        color="grey-darken-4" 
                        size="x-large" 
                        class="rounded-lg font-weight-bold text-none mt-4" 
                        flat
                        type="submit" 
                        :loading="loading"
                    >
                      Register Now
                    </v-btn>

                    <div class="text-center mt-8">
                      <v-btn variant="text" prepend-icon="mdi-arrow-left" class="text-none" color="grey" @click="step = 1">
                        Back to Login
                      </v-btn>
                    </div>
                  </v-form>
                </v-window-item>

              </v-window>
            </v-card>

            <p class="text-center text-caption text-grey-lighten-1 mt-6">
              &copy; 2026 Vocational Evaluation System. All rights reserved.
            </p>

          </v-col>
        </v-row>
      </v-container>
    </v-main>

    <v-snackbar v-model="snackbar.show" :color="snackbar.color" location="top" elevation="0" class="mt-4">
      <div class="text-center w-100 font-weight-bold">{{ snackbar.text }}</div>
    </v-snackbar>
  </v-app>
</template>

<script setup>
/* logic ของคุณคงเดิมทั้งหมดตามที่ส่งมา */
import { ref, computed, reactive, onMounted } from 'vue'
import axios from 'axios'
import { useAuthStore } from '~/stores/auth'
import { useRouter } from 'vue-router'

definePageMeta({
  layout: false
})

const step = ref(1)
const showPass = ref(false)
const loading = ref(false)
const loadingData = ref(false)
const isLogin = computed(() => step.value === 1)
const authStore = useAuthStore()
const router = useRouter()

const data_departments = ref([])
const org_groups = ref([])

const loginData = reactive({ email: '', password: '' })
const regData = reactive({
  email: '', password: '', name_th: '', department_id: null, org_group_id: null
})

const snackbar = reactive({ show: false, text: '', color: 'grey-darken-4' })

const fetchDropdownData = async () => {
  loadingData.value = true
  try {
    const [deptRes, orgRes] = await Promise.all([
      axios.get('http://localhost:7000/api/users/departments_show_all'),
      axios.get('http://localhost:7000/api/users/org_groups_show_all')
    ])
    data_departments.value = deptRes.data.data_departments
    org_groups.value = orgRes.data.data_org_groups
  } catch (error) {
    showSnackbar('Failed to load organizational data', 'error')
  } finally {
    loadingData.value = false
  }
}

onMounted(() => { fetchDropdownData() })

const handleLogin = async () => {
  loading.value = true
  try {
    const response = await axios.post('http://localhost:7000/api/auth/login', {
      email: loginData.email,
      password: loginData.password
    })
    authStore.setAuth(response.data.token, response.data.user)
    showSnackbar('Welcome Back!', 'grey-darken-4')
    
    const role = authStore.user?.role 
    if (role === 'admin') router.push('/EvaluationPeriods')
    else if (role === 'evaluatee') router.push('/EvidenceSubmission')
    else if (role === 'evaluator') router.push('/evaluation_index')
    else router.push('/')
  } catch (error) {
    showSnackbar('Invalid credentials', 'red-lighten-2')
  } finally {
    loading.value = false
  }
}

const handleRegister = async () => {
  loading.value = true
  try {
    const payload = { ...regData }
    await axios.post('http://localhost:7000/api/users/create', payload)
    showSnackbar('Account Created!', 'grey-darken-4')
    setTimeout(() => { step.value = 1 }, 1000)
  } catch (error) {
    showSnackbar('Registration failed', 'red-lighten-2')
  } finally {
    loading.value = false
  }
}

const showSnackbar = (text, color) => {
  snackbar.text = text
  snackbar.color = color
  snackbar.show = true
}
</script>

<style scoped>
/* ปรับสไตล์ Text Field ให้ดูเนียนตา */
:deep(.v-field__input) {
  padding-top: 8px !important;
  font-size: 0.95rem;
}
:deep(.v-label) {
  opacity: 1;
}
</style>