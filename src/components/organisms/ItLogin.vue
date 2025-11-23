<script setup>
import { ref } from 'vue'

const email = ref('')
const password = ref('')
const showPassword = ref(false)

function handleSubmit() {
  console.log('Email:', email.value)
  console.log('Şifre:', password.value)
}
</script>

<template>
  <div class="login-page">
    <div class="login-card">
      <img src="@/assets/itopya-logo.png" class="logo-img" />


      <h2 class="welcome">Hoşgeldiniz</h2>

      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <input
            v-model="email"
            type="email"
            class="input"
            placeholder="E-Posta Adresi"
          />
        </div>
        <div class="form-group">
          <input
            v-model="password"
            :type="showPassword ? 'text' : 'password'"
            class="input"
            placeholder="Şifre"
          />
        </div>
        <label class="checkbox-row">
          <input
            v-model="showPassword"
            type="checkbox"
          />
          <span>Şifreyi Göster</span>
        </label>
        <button type="submit" class="btn-primary">
          Giriş Yap
        </button>
      </form>
      <button type="button" class="link-button">
        Şifremi Unuttum
      </button>
      <button type="button" class="btn-secondary">
        Üye Ol
      </button>
    </div>
  </div>
</template>

<style scoped>
.login-page {
  width: 100%;
  min-height: 420px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 0;
  background: #ffffff;
}

.login-card {
  width: 380px;
  background: #ffffff;
  border-radius: 8px;
  box-shadow: 0 0 12px rgba(0, 0, 0, 0.06);
  padding: 32px 40px 36px;
  text-align: center;
  box-sizing: border-box;
}

.logo-text {
  font-weight: 800;
  font-size: 26px;
  color: #f7931d;
  margin-bottom: 12px;
}

.welcome {
  font-size: 18px;
  margin-bottom: 24px;
}

.form-group {
  margin-bottom: 12px;
}

.input {
  width: 100%;
  padding: 10px 12px;
  border-radius: 4px;
  border: 1px solid #ddd;
  font-size: 14px;
  box-sizing: border-box;
}

.input:focus {
  outline: none;
  border-color: #f7931d;
}

.checkbox-row {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  margin: 8px 0 20px;
}

.btn-primary {
  width: 100%;
  padding: 10px 0;
  border: none;
  border-radius: 4px;
  background: #f7931d;
  color: #fff;
  font-size: 15px;
  cursor: pointer;
  margin-top: 4px;
}

.btn-primary:hover {
  background: #ffa733;
}

.link-button {
  margin-top: 14px;
  border: none;
  background: none;
  color: #222;
  font-size: 13px;
  text-decoration: underline;
  cursor: pointer;
}

.btn-secondary {
  width: 100%;
  margin-top: 14px;
  padding: 10px 0;
  border-radius: 4px;
  border: none;
  background: #dde4ea;
  color: #222;
  font-size: 14px;
  cursor: pointer;
}

.btn-secondary:hover {
  background: #cfd7df;
}
.logo-img {
  width: 180px;
  display: block;
  margin: 0 auto 20px;
}

</style>
