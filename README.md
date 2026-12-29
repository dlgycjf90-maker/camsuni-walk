# 산책 지도 자료

캠핑장 둘레 5km 산책 지도를 그리는 데 쓰는 자료입니다. 파일 이름은 `위도_경도.json` 이고, `index.json` 은 자료가 있는 자리 목록입니다(위도와 경도에 1만을 곱한 값을 차례로 적음).

길은 지도 자료에 이어져 있는 것만 담았습니다. 실제와 다를 수 있으니 현장 안내를 먼저 따르세요.

`w3/` 는 3D로 걸어 보기에 쓰는 자료입니다. 땅의 높낮이, 건물 모양, 숲과 물을 아래 출처의 자료로 만들었습니다. `w3/index.json` 에는 3D 자료가 없는 자리와 일부 길만 있는 자리를 적었습니다.

`w4/` 는 새 판의 3D 자료입니다. 건물 모양과 높이를 국토교통부 GIS건물통합정보로 바꾸었습니다. `w3/` 는 옛 판 앱이 쓰므로 그대로 둡니다.

`n4/` 는 3.00 앱이 `w4/` 에 덧붙여 읽는 자료입니다. 길 이름, 마을과 가게와 정류장 이름, 차로 수, 보도와 골목, 빠졌던 건물, 논밭 자리가 들어 있습니다.

## 출처와 이용 조건

이 자료 묶음은 [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 로 공개합니다.

- 길, 물, 땅, 건물: © [OpenStreetMap 기여자](https://www.openstreetmap.org/copyright) (ODbL), [Overture Maps Foundation](https://overturemaps.org) 2026-12-16.0
- 건물 일부: Qian Shi 외, [A first high-quality vector data of buildings in East Asian countries based on a comprehensive large-scale mapping framework](https://doi.org/10.5281/zenodo.8174931) (Zenodo, 2023, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Overture Maps 에 든 것을 골라 모양을 단순하게 고쳤습니다.
- `w4/` 의 건물: 국토교통부 [GIS건물통합정보](https://www.vworld.kr) 2026-12-09 기준, 브이월드에서 2026-12-27~28 받음(내려받기 화면의 이용 조건 CC BY). 길 둘레 건물만 골라 모양을 단순하게 고치고, 길에 걸린 부분을 깎고, 높이가 없는 건물은 층수로 어림했습니다(전체의 절반쯤은 어림한 높이입니다). 정보제공 목적이며 법적효력이 없습니다. 이 자료에 없는 건물은 위의 자료로 채웠습니다.
- `n4/` 의 길과 이름: OpenStreetMap 기여자(ODbL), Overture Maps(2026-12-16.0). 차로 수와 정류장 이름: 국토교통부 표준노드링크, 전국버스정류장(이용허락범위 제한 없음). 가게 이름: 소상공인시장진흥공단 상가(상권)정보(제한 없음). 관광지와 휴양림: 전국관광지, 전국휴양림 표준데이터(제한 없음). 논밭: Overture Maps land_cover(ESA WorldCover, CC BY 4.0, 고쳐 씀). 건물: Overture Maps buildings(ODbL).
- 가게와 볼 곳 이름: Overture Maps Foundation (CDLA Permissive 2.0 등)
- 높이: USGS SRTM, Mapzen (Terrain Tiles)
- 숲: © ESA WorldCover project 2020 / Contains modified Copernicus Sentinel data (2020) processed by ESA WorldCover consortium (CC BY 4.0)
