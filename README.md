// app.js
const apiKey = "YOUR_API_KEY"; // ← کلید OpenWeatherMap را اینجا قرار بده

const statusEl = document.getElementById("status");
const weatherEl = document.getElementById("weather");
const locBtn = document.getElementById("locBtn");
const refreshBtn = document.getElementById("refreshBtn");
const onlineStateEl = document.getElementById("onlineState");

let lastCoords = null;
let deferredPrompt = null;

// ثبت Service Worker
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('sw.js')
    .then(() => console.log('Service Worker ثبت شد'))
    .catch(err => console.warn('Service Worker ثبت نشد:', err));
}

// نصب PWA prompt handling
window.addEventListener('beforeinstallprompt', (e) => {
  e.preventDefault();
  deferredPrompt = e;
  // می‌تونیم دکمه نصب اختصاصی اضافه کنیم؛ در این نسخه ساده صرفاً پیغام در کنسول:
  console.log('beforeinstallprompt captured');
});

// نشان دادن وضعیت آنلاین/آفلاین
function updateOnlineStatus() {
  onlineStateEl.textContent = navigator.onLine ? "آنلاین" : "آفلاین";
  if (!navigator.onLine) {
    onlineStateEl.classList.add('offline');
  } else {
    onlineStateEl.classList.remove('offline');
  }
}
window.addEventListener('online', updateOnlineStatus);
window.addEventListener('offline', updateOnlineStatus);
updateOnlineStatus();

// توابع کمکی
function showStatus(text) { statusEl.textContent = text; }
function showWeather(data, cached=false) {
  // دادهٔ OpenWeatherMap
  const icon = `https://openweathermap.org/img/wn/${data.weather[0].icon}@2x.png`;
  weatherEl.innerHTML = `
    <h2>${data.name}, ${data.sys.country}</h2>
    <img src="${icon}" alt="${data.weather[0].description}">
    <p>🌡️ ${Math.round(data.main.temp)}°C — ${data.weather[0].description}</p>
    <p>💧 رطوبت: ${data.main.humidity}%</p>
    <p>🕒 به‌روز: ${new Date(data.dt * 1000).toLocaleString()}</p>
    ${cached ? '<p style="color:#b71c1c">⚠️ این داده از کش است (آفلاین یا پاسخ شبکه موجود نبود)</p>' : ''}
  `;
}

async function fetchWeatherByCoords(lat, lon) {
  const url = `https://api.openweathermap.org/data/2.5/weather?lat=${lat}&lon=${lon}&appid=${apiKey}&units=metric&lang=fa`;
  try {
    showStatus('درحال دریافت وضعیت از سرور ...');
    const res = await fetch(url);
    const data = await res.json();
    if (res.ok) {
      // ذخیره در cache قابل خواندن توسط SW (SW نیز این پاسخ را کش می‌کند)
      // همچنین برای استفاده سریع‌تر آن را در Indexed-like ذخیره محلی اضافه می‌کنیم (localStorage)
      try { localStorage.setItem('lastWeather', JSON.stringify(data)); } catch(e){/* ignore */ }
      showStatus('وضعیت به‌روز شد.');
      showWeather(data, false);
    } else {
      throw new Error(data.message || 'خطا از طرف API');
    }
  } catch (err) {
    console.warn('خطا در دریافت از شبکه:', err);
    // تلاش برای بارگذاری از localStorage (کش ساده)
    const last = localStorage.getItem('lastWeather');
    if (last) {
      try {
        const data = JSON.parse(last);
        showStatus('شبکه در دسترس نیست — نمایش آخرین داده کش‌شده');
        showWeather(data, true);
        return;
      } catch(e){}
    }
    showStatus('⚠️ خطا در دریافت وضعیت و هیچ دادهٔ کش‌شده‌ای موجود نیست.');
    weatherEl.innerHTML = '';
  }
}

// گرفتن موقعیت و فراخوانی API
function requestLocationAndFetch() {
  if (!navigator.geolocation) {
    showStatus('مرورگر شما از موقعیت‌یابی پشتیبانی نمی‌کند.');
    return;
  }
  showStatus('درحال دریافت موقعیت کاربر...');
  navigator.geolocation.getCurrentPosition(async (pos) => {
    const lat = pos.coords.latitude;
    const lon = pos.coords.longitude;
    lastCoords = {lat,lon};
    showStatus('موقعیت دریافت شد؛ در حال دریافت وضعیت آب‌وهوا...');
    await fetchWeatherByCoords(lat, lon);
  }, (err) => {
    console.warn(err);
    showStatus('⚠️ اجازه موقعیت داده نشده یا خطا رخ داد.');
  }, { enableHighAccuracy: true, timeout: 10000 });
}

// دکمه‌ها
locBtn.addEventListener('click', requestLocationAndFetch);
refreshBtn.addEventListener('click', () => {
  if (lastCoords) {
    fetchWeatherByCoords(lastCoords.lat, lastCoords.lon);
  } else {
    requestLocationAndFetch();
  }
});

// اگر کاربر از قبل دادهٔ کش‌شده داشته باشد، آن را نشان بدهیم سریع
(function showCachedIfAny(){
  const last = localStorage.getItem('lastWeather');
  if (last) {
    try {
      const data = JSON.parse(last);
      showStatus('نمایش آخرین دادهٔ ذخیره‌شده (برای شروع مجدداً مکان را بگیر).');
      showWeather(data, true);
    } catch(e){}
  }
})();
