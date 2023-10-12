1) Get a shapefile for any area in Korea

 국가정보포털 오픈마켓에서 부산광역시 행정구역시군구_경계 shp파일을 다운받았다.
<img width="1470" alt="스크린샷 2023-10-11 오후 5 45 58" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/0740801c-a91c-4bf1-a9f4-c7f2cce10ead">

 다운받은 shp파일을 QGIS로 불러왔고 OpenStreetMap를 배경지도로 사용했다. 좌표계는 WGS84(EPSG:4326)를 사용했다.
<img width="1470" alt="스크린샷 2023-10-11 오후 5 50 14" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/ae357fe6-3821-4c8a-b0b1-a29a8abd3769">

 속성테이블은 다음과 같다.
<img width="1470" alt="스크린샷 2023-10-12 오후 11 28 04" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/d0399f0e-ab53-4536-a302-ed2ddf91898d">



2) Get a spreadsheet (csv or xls) for the area

 부산공공데이터포털에서 '부산광역시_공동주택 미분양 현황'에 대한 xls파일을 다운받았다.
<img width="1464" alt="스크린샷 2023-10-11 오전 10 56 34" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/5e2457b5-c8ae-4498-9abd-8811ed8d9183">

 Spreadsheet Layers플러그인을 사용하여 xls파일을 불러왔다.
<img width="1470" alt="스크린샷 2023-10-11 오전 11 02 54" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/4a4de069-8f04-4055-be0e-17e5b3067037">
<img width="1470" alt="스크린샷 2023-10-11 오전 11 03 08" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/a2a1076f-9ce4-46e9-a5c1-cf51f7f08a7f">

 속성테이블은 다음과 같다.
<img width="1470" alt="스크린샷 2023-10-12 오후 11 27 09" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/5c5b43b1-7820-4b4d-81ac-6097e5ebdc1a">

 shp파일과 결합한다.
<img width="1470" alt="스크린샷 2023-10-12 오후 11 39 18" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/ca7be968-2aec-4ad9-8492-4f342a983f60">

<img width="1470" alt="스크린샷 2023-10-12 오후 11 40 03" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/f401bbac-9af5-4b18-b41d-2486202ae907">


3) Perform georeferencing

 부산의 관광지중 갈맷길에 대한 지도를 지오레퍼런싱 했다.
![65264626ab2b4](https://github.com/KimChanSeo/KimChanSeo/assets/144189891/d0438d72-0b03-42ae-a69f-88005005c9d8)
 
<img width="1470" alt="스크린샷 2023-10-11 오후 6 19 30" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/87743ed3-633b-4ccf-ae1e-117098dedb72">

 10개의 GCP를 지정한 후 지오레퍼런싱을 했다.
<img width="1470" alt="스크린샷 2023-10-11 오후 5 15 30" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/314de821-adaf-4623-9d25-4e529070da77">

 지오레퍼런싱을 한 결과 배경지도와 거의 일치하나 약간의 오차가 발생했다. 오차의 원인은 지오레퍼런싱에 사용한 이미지의 부산의 지형이 배경지도와 달랐고 좌표가 없는 이미지였기 때문에 배경지도와 대응되는 위치를 GCP로 지정해 좌표를 정했기 때문이다.
<img width="1470" alt="스크린샷 2023-10-11 오후 5 28 22" src="https://github.com/KimChanSeo/KimChanSeo/assets/144189891/acbc632f-9ef1-47d6-b773-9ee0ecfb99b5">


