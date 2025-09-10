# 🌦️ OpenWeather API Testing with Postman

A simple Postman project to demonstrate **API testing skills** for weather data retrieval.  
Includes validation of **status codes**, **response formats**, and **response times**.

---

## ⚙️ Setup

1. Import `OpenWeatherCollection.json` into Postman.
2. Import `OpenWeatherEnv.json` into Postman.
3. Select the environment `OpenWeatherEnv`.
4. Replace the `api_key` variable with your **OpenWeather API key** (no extra spaces!).

> 💡 **Note:** Free OpenWeather API keys work for **Current Weather endpoint only**.  
> 5-Day Forecast or One Call API may require a paid plan.

---

## ▶️ How to Run

1. Open the collection in Postman.
2. Select the environment `OpenWeatherEnv`.
3. Click **Run** on individual requests or use **Collection Runner** to execute all requests.
4. Observe the test results (pass/fail) in Postman.

---

## ✅ Features

- Validate **HTTP response codes** (e.g., `200 OK`)
- Check **response JSON structure** for required fields
- Monitor **response time** for performance

---

## 📝 Example Test

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has weather data", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("weather");
});
