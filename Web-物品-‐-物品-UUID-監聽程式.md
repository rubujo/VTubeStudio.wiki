# Web 物品 UUID 監聽程式範例



[**Web 物品**](https://github.com/rubujo/VTubeStudio/wiki/Web-物品)本質上是在瀏覽器中執行的網站，因此它們本身可以作為 VTS 外掛程式並直接與 VTube Studio 互動。若要與 VTS API（或至少與物品相關的 API 端點）進行互動，Web 物品需要知道自己在 VTS 內部用於識別身分的物品執行個體 UUID（Item Instance UUID）。



關於 Web 物品的更多一般資訊，請參閱[此頁面](https://github.com/rubujo/VTubeStudio/wiki/Web-物品)。



若要取得該 ID，您可以使用以下 JavaScript 程式碼。您必須向 VTube Studio 發送 `vts_web_item_request_item_id` 訊息：



```javascript

window.vuplex.postMessage('vts_web_item_request_item_id');

```



VTube Studio 隨後會將物品 UUID 傳回給您。您可以使用該 ID 來執行諸如移動物品、釘選／取消釘選物品、刪除物品（因瀏覽器處理程序關閉而同時關閉 API 連線）等操作。



[[https://raw.githubusercontent.com/wiki/rubujo/VTubeStudio/img/web_item_api_1.png|width=587px]]



```html

<!DOCTYPE html>

<html lang="en">

   <head>

      <meta charset="UTF-8">

      <meta name="viewport" content="width=device-width, initial-scale=1.0">

      <title>VTS Web Item ID Listener Example</title>

   </head>



   <body>



      <h1>VTS Web Item ID Listener Example</h1>

      <p id="messageDisplay">Waiting for message...</p>

      <p id="itemID">Waiting for item ID...</p>



      <script>

         if (window.vuplex)

         {

             addMessageListener();

         }

         else

         {

             window.addEventListener('vuplexready', addMessageListener);

         }

         

         function addMessageListener()

         {

             window.vuplex.addEventListener('message', function(event)

             {

                 let json = event.data;

                 let jsonParsed = JSON.parse(json);

         

                 // {"apiName": "VTubeStudioWebItemAPI", "messageType": "ItemID", "value": "129b5746777b4d5390ba8b36f4b4a515"}

                 document.getElementById('messageDisplay').textContent = 'Received JSON: ' + json;

                 document.getElementById('itemID').textContent = 'Item ID: ' + jsonParsed.value;

             });



             window.vuplex.postMessage('vts_web_item_request_item_id');

         }

      </script>

   </body>

</html>

```
