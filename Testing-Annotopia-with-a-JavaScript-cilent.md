This is using jQuery AJAX features to connect to the Annotopia server.

	<html>
		<head>
			<title>Annotopia test</title>
			<script src="js/jquery-2.1.0.min.js"></script>
			<script>
				$(document).ready(function() {
					try {
						$.ajax({
							headers: {
								"Content-Type": "application/json; charset=utf-8"
							}
						})
						
						var dataToSend = {
							apiKey: 'testkey'
						};
						
						var savingRequest = $.ajax({
							url: "http://localhost:8080/s/annotation",
							type: "GET",
							dataType: "json",
							data: dataToSend /*,
							beforeSend: function(x) {
								if(x && x.overrideMimeType) {
									x.overrideMimeType("application/json; charset=UTF-8");
								}
							}*/
						}).done(function(data) {
							alert("done");
							console.log(data);
						}).fail(function(what) { 
							alert("error "); 
							console.log(what);
						}).always(function() { 
							// Do nothing
						});
						
						var savingRequest = $.ajax({
							url: "http://localhost:8080/s/annotationset",
							type: "GET",
							dataType: "json",
							data: dataToSend /*,
							beforeSend: function(x) {
								if(x && x.overrideMimeType) {
									x.overrideMimeType("application/json; charset=UTF-8");
								}
							}*/
						}).done(function(data) {
							alert("done");
							console.log(data);
						}).fail(function(what) { 
							alert("error "); 
							console.log(what);
						}).always(function() { 
							// Do nothing
						});
					} catch(e) {
						alert(e);
					}
				});
			</script>
		</head>
		<body>
			
		</body>
	</html>