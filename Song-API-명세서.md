멜론 음악 데이터 불러오기
---


|방식|엔드포인트|상세 예시|
|:---:|:-----:|:---------------------------------------:|
|GET|/api/hi|Hi|
|GET|/api/song/{id}<br><br>EX] /api/song/12|{<br>_id: {<br>timestamp: 1610710327,<br>date: "2021-01-15T11:32:07.000+00:00"<br>},<br>id: 12,<br>song_gn_dtl_gnr_basket: [<br>"GN1701"<br>],<br>issue_date: "20080527",<br>album_name: "Positively The Most",<br>album_id: 166227,<br>artist_id_basket: [<br>236766<br>]<br>song_name: "So In Love",<br>song_gn_gnr_basket: [<br>"GN1700"<br>],<br>artist_name_basket: [<br>"Joanie Sommers"<br>]<br>}|
|GET|/api/songs|{_id: {timestamp: 1610710327, ...}, <{_id: {timestamp: 1610710327, ...}, ...|