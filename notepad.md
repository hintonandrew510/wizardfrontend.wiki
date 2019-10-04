<html>
  <head>
    <!--Load the AJAX API-->
    <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
    <script type="text/javascript">
    
       class ChartDataPoint {
    constructor(year, sales, expenses, profit) {
        this.year = year;
        this.sales= sales;
        this.expenses = expenses;
        this.profit= profit;
    }
  
}
      
      
      var arrayClass= [];
        let x = new ChartDataPoint("2012",2,3,5); 
         let y = new ChartDataPoint("2011",2,3,4); 
          let w = new ChartDataPoint("2013",1,2,2);
       arrayClass.push(x);
       arrayClass.push(y);
            arrayClass.push(w);
      



      // Load the Visualization API and the corechart package.
       google.charts.load('current', {'packages':['bar']});
      google.charts.setOnLoadCallback(drawChart);



      // Callback that creates and populates a data table,
      // instantiates the pie chart, passes in the data and
        // Create the data table.
        
      // draws it.
      function drawChart() {


       var data = new google.visualization.DataTable();
          data.addColumn('string', 'Topping');
          data.addColumn('number', 'sales');
 data.addColumn('number', 'expenses');
 data.addColumn('number', 'profit');
       
        data.addRow('Year', 'Sales', 'Expenses', 'Profit');
        for (i = 0; i < arrayClass.length; i++) {
           // var name = name = arrayClass[i].x;
            //value = arrayClass[i].y;
            
            data.addRow([arrayClass[i].year, arrayClass[i].sales,arrayClass[i].expenses,arrayClass[i].profit]);
          
        }
      
         var options = {
          chart: {
            title: 'Company Performance',
            subtitle: 'Sales, Expenses, and Profit: 2014-2017',
            'width':400,
             'height':300
          }
        };

      
     

        // Instantiate and draw our chart, passing in some options.
        var chart = new google.visualization.PieChart(document.getElementById('chart_div'));
        chart.draw(data, options);
      }
    </script>
  </head>

  <body>
    <!--Div that will hold the pie chart-->
    <div id="chart_div"></div>
  </body>
</html>