<!DOCTYPE html>
<html>
   <head>
      <title>Page Title</title>
      <link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css">
   </head>
   <body>

<style>
.numbers {
    line-height:10px;
}

p {

  font-size: 150%;
  word-spacing: 10px;

}
.numbers u:after {
    content: "\00a0\00a0\00a0\00a0\00a0\00a0";
}

</style>
<div class="numbers">

    <p>aertrtarr <u>One</u></p>
    <p>Two</p>
    <p>Three</p>
    <p>Four</p>
    <p>Five</p>
    
</div>

      <style>
         .vertical-center {
         margin: 0;
         position: absolute;
         top: 50%;
         -ms-transform: translateY(-50%);
         transform: translateY(-50%);
         }
         p.big {
         line-height: 1.8;
         }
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
         input[type="checkbox"]{
         -webkit-appearance: initial;
         appearance: initial;
         background: gray;
         width: 40px;
         height: 40px;
         border: none;
         position: relative;
         }
         input[type="checkbox"]:checked {
         background: red;
         }
         input[type="checkbox"]:checked:after {
         /* Heres your symbol replacement */
         content: "X";
         color: #fff;
         /* The following positions my tick in the center, 
         * but you could just overlay the entire box
         * with a full after element with a background if you want to */
         position: absolute;
         left: 50%;
         top: 50%;
         -webkit-transform: translate(-50%,-50%);
         -moz-transform: translate(-50%,-50%);
         -ms-transform: translate(-50%,-50%);
         transform: translate(-50%,-50%);
         /*
         * If you want to fully change the check appearance, use the following:
         * content: " ";
         * width: 100%;
         * height: 100%;
         * background: blue;
         * top: 0;
         * left: 0;
         */
         }
      </style>
      <div  class="w3-container">
         <p>
         <h3>Determining a business’ needed investment in target.</h3>
      </div>
      <div class="w3-row">
         <p>A. What percentage of your “target” consumers are Men? </p>
      </div>
      <div class="w3-row">
         <p>B. What is the perceived income of your “target” consumer’s household </p>
      </div>
      <div class="w3-row">
         <div class="w3-col m1 w3-center"><input type="checkbox" /></div>
         <div class="w3-col m2 w3-center">Under 50+</div>
         <div class="w3-col m1 w3-center"><input type="checkbox" /></div>
         <div class="w3-col m2 w3-center">Under 50+</div>
         <div class="w3-col m1 w3-center"><input type="checkbox" /></div>
         <div class="w3-col m2 w3-center">Under 50+</div>
         <div class="w3-col m1 w3-center"><input type="checkbox" /></div>
         <div class="w3-col m2 w3-center">Under 50+</div>
      </div>
      <div>
         <p>
            C. How else would you describe your ideal “target” consumer  (i.e. geo-targeting, home value, behavior,    lifestyle, interests, family structure, etc)? 
         </p>
      </div>
      <div>
         <h4>A Lenograph is a picture of consumption by target values expressed by ratings 1-10, ten being highest.</h4>
      </div>
      </div>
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