# Slot Machine Date Picker

You pick the month and year. A slot machine picks the day. Missed your birthday by one digit? Spin again.

[**Try the live demo**](https://slot-machine-date-picker.apoorvdarshan.com) · A ’90s-style registration form built for Bad UI Battle.

<div align="center">
  <a href="https://slot-machine-date-picker.apoorvdarshan.com">
    <img src="assets/thumbnail.png" alt="Retro registration form with two slot machine reels for the day of birth" width="500">
  </a>
</div>

## Try for a leap day

1. Enter a made-up name, select a gender, and choose **February 2000**.
2. Press **spin** and watch the two reels stop a beat apart.
3. Press **submit** to see the birthday you landed on, or spin again. **Try again** resets the form after submission.

The catch: you could spin forever. The picker checks the month alone, so even in a leap year, February ends on the 28th.

| Month selected when you spin | Possible days |
| --- | --- |
| February | 01–28 |
| April, June, September, November | 01–30 |
| All other months | 01–31 |

Changing the month keeps the last spin, so spin again if you switch to a shorter month. The age shown is simply the current year minus the selected year.

**Use fictional details.** The form shows results in your browser and logs the entries to the developer console. It doesn't create an account. The live site also has a separate visitor counter.

## Run locally

```sh
git clone https://github.com/apoorvdarshan/slot-machine-date-picker.git
cd slot-machine-date-picker
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). You can also open `index.html` directly. No build step or package install is required.

## Behind the reels

- [HTML](index.html) and [responsive CSS](styles.css) give the form its ’90s look. Font Awesome icons load from cdnjs.
- [Vanilla JavaScript](script.js) preloads the machine background and ten digit images behind a progress bar. It picks the day before the animation starts, then slows each reel to a stop with `requestAnimationFrame`.
- The Web Audio API generates the clicks and victory chime with square waves.

## License

[MIT](LICENSE) © 2025 Apoorv Darshan

---

<div align="center">

### Made with ❤️ by Apoorv Darshan

[![Website](https://img.shields.io/badge/Website-00C7B7?style=for-the-badge&logo=google-chrome&logoColor=white)](https://apoorvdarshan.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/apoorvdarshan)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/apoorvdarshan)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/apoorvdarshan/)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ad13dtu@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@apoorvdarshan)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/apoorvxi)

</div>
