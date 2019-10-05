<html>
  <head>
     <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
  <script type="text/javascript">
    google.charts.load("current", {packages:['corechart']});
    google.charts.setOnLoadCallback(drawChart);
    function drawChart() {
      var data = google.visualization.arrayToDataTable([
        ["Element", "Density", { role: "style" } ],
        ["Jan", 7000, "red"],
        ["Feb", 9000, "blue"],
        ["Mar", 8000, "green"],
        ["Apr", 5600, "green"],
         ["May", 6000, "red"],
          ["Jun", 8000, "green"],
           ["Jul", 5555, "green"],
            ["Aug", 7777, "green"],
            ["Sep", 8787, "green"],
           ["Oct", 5678, "blue"],
            ["Nov", 7777, "green"],
            ["Dec", 5000, "blue"]
      ]);

      var view = new google.visualization.DataView(data);
      view.setColumns([0, 1,
                       { calc: "stringify",
                         sourceColumn: 1,
                         type: "string",
                         role: "annotation" },
                       2]);

      var options = {
        title: "Density of Precious Metals, in g/cm^3",
        width: 900,
        height: 800,
        bar: {groupWidth: "30"},
        legend: { position: "none" },
      };
      var chart = new google.visualization.ColumnChart(document.getElementById("columnchart_values"));
      chart.draw(view, options);
  }
  </script>
<div id="columnchart_values" style="width: 900px; height: 700px;"></div>

Loading
</html>
