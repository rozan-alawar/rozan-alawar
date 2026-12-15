<a href="https://rozan-pi.vercel.app/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./showcase/intro-still.svg"><img src="./showcase/intro.svg" alt="Rozan Abu Alawar — Flutter developer for iOS and Android. Visit my portfolio" width="100%"></picture></a>

I’ve spent **4+ years building and testing Flutter apps** for iOS and Android. My work ranges from a 604-page Quran reader that works offline to voice navigation for women looking for support services in Gaza.

[Portfolio](https://rozan-pi.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/rozan-alawar/) · [Explore the code](#code-and-data)

## Mobile apps

<p align="center">
  <a href="https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/mushaf-qatar.md"><img src="./showcase/mushaf-qatar.svg" alt="Mushaf Qatar — Offline reading. Open project and downloads" width="49%"></a>
  <a href="https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/noor-go.md"><img src="./showcase/noor-go.svg" alt="NOOR GO — Ride booking. Open project and downloads" width="49%"></a>
</p>

<p align="center">
  <a href="https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/medsupport-gaza.md"><img src="./showcase/medsupport-gaza.svg" alt="MedSupport Gaza — Telemedicine. Open project and downloads" width="49%"></a>
  <a href="https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/amal.md"><img src="./showcase/amal.svg" alt="Amal — Voice navigation. Open project and downloads" width="49%"></a>
</p>

<p align="center">
  <a href="https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/athkary.md"><img src="./showcase/athkary.svg" alt="Hisn Almuslim · Athkary — Daily Adhkar. Open project and downloads" width="49%"></a>
  <a href="https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/alsahaba-radio.md"><img src="./showcase/alsahaba-radio.svg" alt="Alsahaba Radio — Live radio. Open project and downloads" width="49%"></a>
</p>

<details>
<summary><strong>Store links for all 7 apps · Google Play and App Store</strong></summary>

| Project | Android | iOS |
| --- | --- | --- |
| [Mushaf Qatar](https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/mushaf-qatar.md) | [Google&nbsp;Play][qatar-android] | [App&nbsp;Store][qatar-ios] |
| [NOOR GO · Rider](https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/noor-go.md) | [Google&nbsp;Play][noorgo-android] | [App&nbsp;Store][noorgo-ios] |
| [NOOR GO · Driver](https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/noor-go.md) | [Google&nbsp;Play][driver-android] | [App&nbsp;Store][driver-ios] |
| [MedSupport Gaza](https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/medsupport-gaza.md) | [Google&nbsp;Play][medsupport-android] | [App&nbsp;Store][medsupport-ios] |
| [Amal](https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/amal.md) | [Google&nbsp;Play][amal-android] | [App&nbsp;Store][amal-ios] |
| [Hisn Almuslim · Athkary](https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/athkary.md) | [Google&nbsp;Play][athkary-android] | [App&nbsp;Store][athkary-ios] |
| [Alsahaba Radio](https://github.com/rozan-alawar/rozan-alawar/blob/main/showcase/alsahaba-radio.md) | [Google&nbsp;Play][radio-android] | [App&nbsp;Store][radio-ios] |

</details>

## Code and data

**[Finance Assistant](https://github.com/rozan-alawar/Finance-Assistent)** · Flutter and Cubit  
I built tools for tracking spending, monthly budgets and shared bills. [Explore the budget feature](https://github.com/rozan-alawar/Finance-Assistent/tree/main/lib/src/features/budget)

**[Mobile App Early Warning System](https://github.com/rozan-alawar/app-early-warning-system)** · Python and Streamlit  
I built a tool to flag critical Google Play reviews and compare recurring issues across apps. [Try it live](https://app-early-warning.streamlit.app/)

<details>
<summary>How I evaluated the review classifier</summary>

I analyzed 600 reviews from three apps and used one- and two-star ratings as a proxy for critical feedback. I prioritized recall because a missed complaint could leave a release issue unnoticed. The Random Forest model flagged **78.9% of the reviews labeled critical in the test set**.

[Feature extraction](https://github.com/rozan-alawar/app-early-warning-system/blob/main/features.py) · [Model code](https://github.com/rozan-alawar/app-early-warning-system/blob/main/model.py)

</details>

**[Food Demand Analysis](https://github.com/rozan-alawar/food-demand-analysis)** · Forecasting  
I used 145 weeks of orders from 77 fulfillment centers to estimate how much food to buy. [Forecast notebook](https://github.com/rozan-alawar/food-demand-analysis/blob/main/notebooks/07_forecast_purchase.ipynb) · [Report in Arabic](https://github.com/rozan-alawar/food-demand-analysis/blob/main/reports/report.md)

<details>
<summary><strong>Tools I use to build, test and release apps</strong></summary>

- **Mobile** · Flutter, Dart, Riverpod, BLoC, Cubit, Provider and GetX
- **Data and APIs** · REST APIs, Firebase Authentication, Cloud Firestore and MySQL
- **Testing and delivery** · Functional testing, Postman, Git, Codemagic and TestFlight

</details>

[qatar-android]: https://play.google.com/store/apps/details?id=com.islamweb.ns.quran
[qatar-ios]: https://apps.apple.com/us/app/mushaf-qatar-%D9%85%D8%B5%D8%AD%D9%81-%D9%82%D8%B7%D8%B1/id500544210
[noorgo-android]: https://play.google.com/store/apps/details?id=com.paradox.noorgo_customer
[noorgo-ios]: https://apps.apple.com/us/app/noor-go/id6754198953
[driver-android]: https://play.google.com/store/apps/details?id=com.paradox.noorgo_driver
[driver-ios]: https://apps.apple.com/us/app/noor-go-driver/id6754612777
[medsupport-android]: https://play.google.com/store/apps/details?id=com.medsupport.medgaza
[medsupport-ios]: https://apps.apple.com/us/app/medsupport-gaza/id6759214683
[amal-android]: https://play.google.com/store/apps/details?id=com.wac_gaza_hope.gbv
[amal-ios]: https://apps.apple.com/us/app/amal-app-%D8%AA%D8%B7%D8%A8%D9%8A%D9%82-%D8%A3%D9%85%D9%84/id6748066867
[athkary-android]: https://play.google.com/store/apps/details?id=com.wepioners.hisnalmuslim
[athkary-ios]: https://apps.apple.com/sa/app/%D8%AD%D8%B5%D9%86-%D8%A7%D9%84%D9%85%D8%B3%D9%84%D9%85-%D8%A3%D8%B0%D9%83%D8%A7%D8%B1%D9%8A/id6761679344
[radio-android]: https://play.google.com/store/apps/details?id=com.sahaba.radio
[radio-ios]: https://apps.apple.com/us/app/%D8%A5%D8%B0%D8%A7%D8%B9%D8%A9-%D8%A7%D9%84%D8%B5%D8%AD%D8%A7%D8%A8%D8%A9/id1627046327
