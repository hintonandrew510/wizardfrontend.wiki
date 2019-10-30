<!DOCTYPE html>
<html>
   <head>
      <title>Page Title</title>
   </head>
   <body>
      <style>
         .flip {
         transform: scale(-1,1);
         }
         .some-page-wrapper {
         margin: 15px;
         border-color: red;
         }
         .row {
         display: flex;
         flex-direction: row;
         flex-wrap: wrap;
         width: 100%;
         }
         .column {
         display: flex;
         height: 100px;
         flex-direction: column;
         flex-basis: 100%;
         flex: 1;
         align-items: center;
         justify-content: center;
         text-align: center;
         }
         .column.normal {
         border: 1px solid black;
         }
         .column.dark-left {
         border-left: 3px solid black;
         }
         .column.dark-right {
         border-right: 3px solid black;
         }
         .column.dark-bottom {
         border-bottom: 3px solid black;
         }
         .column.dark-top {
         border-top: 3px solid black;
         }
         .column.no-border {
         border: none;
         }
         .column.no-border-right {
         border-right: none;
         }
         .column.top-header {
         background-color: yellow;
         font-size: large;
         font-weight: bold;
         }
         .column.sub-header {
         font-size: large;
         font-weight: bold;
         }
      </style>
      <div class='some-page-wrapper'>
         <div class='row'>
            <div class='column no-border'>
            </div>
            <div class='column no-border'>
            </div>
            <div class='column no-border'>
               <svg class="flip" height="50px" style="enable-background:new 0 0 32 24;" version="1.1" viewBox="0 0 32 24" width="40px" xml:space="preserve" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
                  <g id="Layer_1"/>
                  <g id="curved_x5F_arrow">
                     <path d="M28,14c0-7.73-6.27-14-14-14S0,6.27,0,14C0,8.477,4.477,4,10,4s10,4.477,10,10v2h-4l8,8l8-8h-4V14z" style="fill:red;"/>
                  </g>
               </svg>
            </div>
            <div class='column dark-left no-border-right dark-top top-header'>
               Target
            </div>
            <div class='column dark-right dark-top top-header'>
               85%
            </div>
            <div class='column  no-border'>
               <svg height="40px" style="enable-background:new 24 32 0 0;" version="1.1" viewBox="0 0 32 24" width="40px" xml:space="preserve" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
                  <g id="Layer_1"/>
                  <g id="curved_x5F_arrow">
                     <path d="M28,14c0-7.73-6.27-14-14-14S0,6.27,0,14C0,8.477,4.477,4,10,4s10,4.477,10,10v2h-4l8,8l8-8h-4V14z" style="fill:red;"/>
                  </g>
               </svg>
            </div>
            <div class='column  no-border'>
            </div>
         </div>
         <div class='row'>
            <div class='column no-border'>
            </div>
            <div class='column normal sub-header'>
               12-18
            </div>
            <div class='column normal sub-header'>
               19-25
            </div>
            <div class='column normal dark-left sub-header'>
               26-35
            </div>
            <div class='column normal dark-right sub-header'>
               36-45
            </div>
            <div class='column normal sub-header'>
               46-55
            </div>
            <div class='column normal sub-header'>
               56 +
            </div>
         </div>
         <div class='row'>
            <div class='column  no-border sub-header'>
               Have
            </div>
            <div class='column normal'>
               0
            </div>
            <div class='column normal'>
               3
            </div>
            <div class='column normal dark-left'>
               5
            </div>
            <div class='column normal dark-right'>
               8
            </div>
            <div class='column normal'>
               9
            </div>
            <div class='column normal'>
               10
            </div>
         </div>
         <div class='row'>
            <div class='column  no-border'>
               Want
            </div>
            <div class='column normal'>
               0
            </div>
            <div class='column normal'>
               7
            </div>
            <div class='column normal dark-left dark-bottom'>
               10
            </div>
            <div class='column normal dark-right dark-bottom'>
               10
            </div>
            <div class='column normal'>
               9
            </div>
            <div class='column normal'>
               8
            </div>
         </div>
      </div>
   </body>
</html>