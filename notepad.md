<!DOCTYPE html>
<html lang="en">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.0/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.0/js/bootstrap.min.js"></script>
</head>
<body>

<div class="container">
  <h2>Striped Rows</h2>
  <p>The .table-striped class adds zebra-stripes to a table:</p>            
  <table class="table table-striped">
    <thead>
      <tr>
        <th>Media</th>
        <th>Jan</th>
        <th>Feb</th>
        <th>Mar</th>
        <th>Apr</th>
        <th>May</th>    
        <th>Jun</th>
        <th>Jul</th>
        <th>Aug</th>
        <th>Sep</th>
        <th>Oct</th> 
        <th>Nov</th>
        <th>Dec</th> 
        <th>Total</th> 
      </tr>
    </thead>
    <tbody>
      <!-- existing data could optionally be included here --> 
     </tbody>
      <tfoot>
        <!-- existing data could optionally be included here --> 
   
     </tfoot>
  </table>
</div>
<template id="productrow">
   <tr>
        <td>www</td>
        <td>1</td>
        <td>2</td>
        <td>3</td>
        <td>4</td>
        <td>5</td>
        <td>6</td>
        <td>7</td>
        <td>8</td>
        <td>9</td>
        <td>10</td>
         <td>11</td>
        <td>12</td>
        <td>110</td>
      </tr>
</template>

<template id="footerrow">
    <tr>
        <td>total</td>
        <td>1</td>
        <td>2</td>
        <td>3</td>
        <td>4</td>
        <td>5</td>
        <td>6</td>
        <td>7</td>
        <td>8</td>
        <td>9</td>
        <td>10</td>
         <td>11</td>
        <td>12</td>
        <td>110</td>
      </tr>
</template>
<script>
// Test to see if the browser supports the HTML template element by checking
// for the presence of the template element's content attribute.
if ('content' in document.createElement('template')) {

    //remove all nodes
	
    $( "#productrow" ).empty();
    // Instantiate the table with the existing HTML tbody    
    // and the row with the template
    var template = document.querySelector('#productrow');

    // Clone the new row and insert it into the table
    var tbody = document.querySelector("tbody");
    

    for (i = 0; i < 5; i++) {
    var clone = document.importNode(template.content, true);
         var td = clone.querySelectorAll("td");
          td[0].textContent = "www"; //label
          td[1].textContent = "4"; //
          td[2].textContent = "2";
     //tbody.push(clone);

    tbody.appendChild(clone);
     }
    var td = clone.querySelectorAll("td");
    td[0].textContent = "www";
    td[1].textContent = "2";

    //tbody.appendChild(clone);

    // Clone the new row and insert it into the table
    var clone2 = document.importNode(template.content, true);
    td = clone2.querySelectorAll("td");
    td[0].textContent = "ddd";
    td[1].textContent = "2";

   // tbody.appendChild(clone2);

} else {
  // Find another way to add the rows to the table because 
  // the HTML template element is not supported.
}
</script>


<script>
// Test to see if the browser supports the HTML template element by checking
// for the presence of the template element's content attribute.
if ('content' in document.createElement('template')) {

    // Instantiate the table with the existing HTML tfoot
    // and the row with the template
    var template = document.querySelector('#footerrow');

    // Clone the new row and insert it into the table
    var tfoot = document.querySelector("tfoot");
    var clone = document.importNode(template.content, true);
    var td = clone.querySelectorAll("td");
    td[1].textContent = "1";
    td[2].textContent = "2";

    tfoot.appendChild(clone);

  

} else {
  // Find another way to add the rows to the table because 
  // the HTML template element is not supported.
}
</script>





</body>
</html>