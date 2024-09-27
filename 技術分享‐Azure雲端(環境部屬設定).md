https://ithelp.ithome.com.tw/articles/10304325
</br>
技術文章
<h2>環境部屬(連線雲端db)</h2>
<p>當你要在本地打開網站，並且要連Azure的Db時
<p>請先依照以下步驟，增加本地的環境</p>
<ul>
<li>1.先對本機右鍵，並且選取內容</li>
<li>2.並且點選{進階系統設定}</li>
<li>3.點選環境變數>(按)新增</li>
<img src="https://github.com/user-attachments/assets/447f972e-b922-4afd-a675-0891c7212e9d">
<li>4.把網路環境的(line群組的記事本) 貼上去</li>
<li>5.確認appsettings.json 連接資料庫應該只有 "DefaultConnection": ""</li>
<img src="https://github.com/user-attachments/assets/3e18869b-a2fc-41ba-85b3-3ded210b3c56">
<li>完成以上步驟就是確定當你啟動時，所連接的資料庫就是雲端資料庫</li>
</ul>

***

<p>這裡要注意，如果你有部分的跳轉是有網址的，像是變數設定baseaddress，已經是雲端的(上線)的連接埠，你以當地開啟，會有部分功能沒辦法使用，所以記得把
https://bpmplus.azurewebsites.net 這段改成https://localhost:7129全部取代，就可以正常使用。
</p>
<p>如果不行的話可能要去launchSettings.json這裡設定applicationUrl</p>
<img src="https://github.com/user-attachments/assets/20261163-a3ef-43ac-ac12-5221ce0f0c0e">
<h2>改成本地db</h2>
<p>需要先把環境變數抽離</p>
<ul>
<li>1.依照以上環境設定的步驟改成編輯(減掉一個字母或是刪除)</li>
<li>2.編輯後再按確定(沒按不會儲存)</li>
<li>3.之後到Visual Studio上確認SQLdb 沒有資料庫 </li>
<li>4.appsettings 必須改回當地local的連線設定</li>
<p>"DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=BPMPlus;Encrypt=True;Trusted_Connection=True;MultipleActiveResultSets=true"</p>
<li>5.完成後，就直接再Update-Database</li>
<li>6.完成後連線就是連接本地的了</li>
</ul>
