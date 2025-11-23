<script setup>
import { ref } from 'vue'

const firstName = ref('')
const lastName = ref('')
const email = ref('')
const password = ref('')
const passwordRepeat = ref('')
const showPassword = ref(false)

const allowConsent = ref(false)
const allowCampaign = ref(false)
const acceptContract = ref(false)
const acceptKvkk = ref(false)

function handleSubmit() {
  console.log('Ad:', firstName.value)
  console.log('Soyad:', lastName.value)
  console.log('Email:', email.value)
  console.log('Şifre:', password.value)
  console.log('Şifre (tekrar):', passwordRepeat.value)
  console.log('Rıza:', allowConsent.value)
  console.log('Kampanya:', allowCampaign.value)
  console.log('Sözleşme:', acceptContract.value)
  console.log('KVKK:', acceptKvkk.value)
}
</script>

<template>
  <div class="register-page">
    <div class="register-card">
      <img src="@/assets/itopya-logo.png" class="logo-img" />


      <form @submit.prevent="handleSubmit">
        <div class="row">
          <input
            v-model="firstName"
            type="text"
            class="input half"
            placeholder="Adınız"
          />
          <input
            v-model="lastName"
            type="text"
            class="input half"
            placeholder="Soyadınız"
          />
        </div>

        <input
          v-model="email"
          type="email"
          class="input"
          placeholder="E-Posta Adresi"
        />

        <input
          v-model="password"
          :type="showPassword ? 'text' : 'password'"
          class="input"
          placeholder="Şifre"
        />

        <input
          v-model="passwordRepeat"
          :type="showPassword ? 'text' : 'password'"
          class="input"
          placeholder="Şifre (Tekrar)"
        />

        <label class="checkbox-row center">
          <input v-model="showPassword" type="checkbox" />
          <span>Şifreyi Göster</span>
        </label>

        <div class="agreements">
          <label class="checkbox-row">
            <input v-model="allowConsent" type="checkbox" />
            <span>
              <strong>Rıza Metni</strong> kapsamında elektronik ileti almak istiyorum.
            </span>
          </label>

          <label class="checkbox-row">
            <input v-model="allowCampaign" type="checkbox" />
            <span>
              <strong>Kampanyalar ile ilişkili</strong> SMS / E-Posta iletileri almak istiyorum.
            </span>
          </label>

          <label class="checkbox-row">
            <input v-model="acceptContract" type="checkbox" />
            <span>
              <strong>Üyelik Sözleşmesi</strong>'ni okudum, onaylıyorum.
            </span>
          </label>

          <label class="checkbox-row">
            <input v-model="acceptKvkk" type="checkbox" />
            <span>
              <strong>KVKK Aydınlatma Metni</strong>'ni okudum, onaylıyorum.
            </span>
          </label>
        </div>

        <button type="submit" class="btn-primary">
          Üye Ol
        </button>
      </form>
    </div>
  </div>
</template>

<style scoped>
.register-page {
  width: 100%;
  min-height: 420px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 0;
  background: #ffffff;
}

.register-card {
  width: 420px;
  background: #ffffff;
  border-radius: 8px;
  box-shadow: 0 0 12px rgba(0, 0, 0, 0.06);
  padding: 32px 40px 36px;
  box-sizing: border-box;
}

.logo-text {
  font-weight: 800;
  font-size: 26px;
  color: #f7931d;
  margin-bottom: 22px;
  text-align: center;
}

.row {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}

.input {
  width: 100%;
  padding: 10px 12px;
  border-radius: 4px;
  border: 1px solid #ddd;
  font-size: 14px;
  box-sizing: border-box;
  margin-bottom: 10px;
}

.input.half {
  width: 100%;
}

.input:focus {
  outline: none;
  border-color: #f7931d;
}

.checkbox-row {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  font-size: 13px;
  margin-bottom: 8px;
}

.checkbox-row.center {
  justify-content: center;
  margin: 8px 0 16px;
}

.agreements {
  text-align: left;
  margin-bottom: 16px;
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
.logo-img {
  width: 180px;
  display: block;
  margin: 0 auto 20px;
}

</style>
