<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const clickLogged = ref(false)
const response = ref(null)
const error = ref(null)
const errorQueryString = ref(null)
const postbackUrl = ref('')

const sub3 = ref('')
const sub6 = ref('')
const ua = ref(window.navigator.userAgent)
const ip = ref('')

const urlParams = new URLSearchParams(window.location.search)
sub3.value = urlParams.get('sub3') || crypto.randomUUID()
sub6.value = urlParams.get('sub6') || 'test_user_id'

onMounted(async () => {
    try {
        const res = await axios.get('https://api.ipify.org?format=json')
        ip.value = res.data.ip
    } catch (err) {
        ip.value = 'unknown'
    }
})

const logClick = async (includeClickid) => {
    try {
        postbackUrl.value = includeClickid
            ? `https://offers-rocket.affise.com/postback?clickid=${sub3.value}&goal=signup`
            : `https://offers-rocket.affise.com/postback?sub3=${sub3.value}&sub6=${sub6.value}&ip=${ip.value}&ua=${encodeURIComponent(ua.value)}&event_type=conversion`;

        const testResponse = await axios.get(postbackUrl.value);
        console.log('Test Response:', testResponse.data);
    } catch (err) {
        console.error('Error:', err.message);
        console.error('Postback URL:', postbackUrl.value);
        error.value = `Network Error: ${err.message}`;
    }
};
</script>


<template>
    <main>
        <h1>Partner Page (Affilka)</h1>
        <p>sub3: <strong>{{ sub3 }}</strong></p>
        <p>sub6: <strong>{{ sub6 }}</strong></p>
        <p>IP: <strong>{{ ip }}</strong></p>
        <p>UA: <strong>{{ ua }}</strong></p>
        <div>
            <button @click="logClick(true)" >
                Log Click with Click ID (S2S)
            </button>
            <br />
            <button @click="logClick(false)">
                Log Click without Click ID (Probabilistic)
            </button>
        </div>
        <div v-if="postbackUrl">
            <p>Postback URL:</p>
            <p class="break-all">{{ postbackUrl }}</p>
        </div>
    </main>
</template>