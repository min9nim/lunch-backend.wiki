기능 | path | method | payload
--- | --- | --- | ---
신규 | /add | POST | `{"menu":"떡복이","restaurant":"옥련동할머니","location":"올리브","lastVisited":"20181026","etc":""}`
수정 | /edit | POST | `{"_id":"5bcb0ccc25efd480f6fae83c","seq":"FVNlRWkkU","menu":"부대찌개","restaurant":"뽕나무쟁이","location":"우림2차 1층","lastVisited":"20180228","etc":"라면/밥 무한리필","__v":0}`
목록조회 | /list | GET | 없음
삭제 | /remove | POST | `{"seq":"gPs51qhD8"}`
