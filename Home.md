<!DOCTYPE HTML><%@page language="java"
	contentType="text/html; charset=ISO-8859-1" pageEncoding="ISO-8859-1"%>

<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
</head>


<body>


<div class="container">
  <h2>Dynamic Tabs</h2>
  <p>To make the tabs toggleable, add the data-toggle="tab" attribute to each link. Then add a .tab-pane class with a unique ID for every tab and wrap them inside a div element with class .tab-content.</p>

  <ul class="nav nav-tabs nav-justified ">
    <li class="active "><a data-toggle="tab" href="#home">Lobby</a></li>
    <li><a data-toggle="tab" href="#menu1">Dobar</a></li>
    <li><a data-toggle="tab" href="#menu2">Loš</a></li>
    <li><a data-toggle="tab" href="#menu3">Zao</a></li>
  </ul>

  <div class="tab-content">
    <div id="home" class="tab-pane fade in active">
      
      <div class="panel panel-default " style="width:100%;height:500px;">
      <div class="panel-heading">Panel Heading1</div>
  	  <div class="panel-body" style="padding:0px;">
  	    <DIV style="width:80%;" class="col-lg-1">
  	       <h3>HOME</h3>
            <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
         </DIV>
         <DIV id="room1users" style="width:20%;height:400px; padding:1px;background-color:HoneyDew;overflow: auto" class="col-md-2;" >
         <ul style="height:400px;">
			<li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
           <li  id ="user1">user1</li>
            <li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
            <li  id ="user1">user1</li>
            	<li  id ="user1">user1</li>
			<li id ="user1">user1</li>
			<li  id ="user1">user1</li>
           <li  id ="user1">user1</li>
            <li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
            <li  id ="user1">user1</li>
            	<li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
           <li  id ="user1">user1</li>
            <li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
            <li  id ="user1">user1</li>
            	<li  id ="user1">user1</li>
			<li id ="user1">user1</li>
			<li  id ="user1">user1</li>
           <li  id ="user1">user1</li>
            <li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
			<li  id ="user1">user1</li>
            <li  id ="user1">user1</li>
            </ul>
         </DIV>
      </div> 
      </div>   
    </div>
    <div id="menu1" class="tab-pane fade">
      <h3>Menu 1</h3>
      <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
    </div>
    <div id="menu2" class="tab-pane fade">
      <h3>Menu 2</h3>
      <p>Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam.</p>
    </div>
    <div id="menu3" class="tab-pane fade">
      <h3>Menu 3</h3>
      <p>Eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo.</p>
    </div>
  </div>
</div>
<script type="text/javascript">
$('a[data-toggle="tab"]').on('shown.bs.tab', function (e) {
  var target = $(e.target).attr("href");
  $( "#room1users" ).append( "  <p align='center' id ='user3'>user3</P>" );
   $( "#user1" ).remove();
});
</script>
</body>
</html>
