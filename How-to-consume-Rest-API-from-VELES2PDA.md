1. put jquery-1.11.3.js under /veles2pda/libs/
2. put this jqeury ajax POST call wherever you want.
3. I put this in /veles2pda/menu/top.asp
	
        <script type="text/javascript" src="/VELES2PDA/libs/jquery-1.11.3.min.js"></script>
	<script language="javascript">
		jQuery.support.cors = true;

		$(document).ready(function(){
		    var ip_address = '<%=Request.servervariables("REMOTE_ADDR")%>';
		    var usr_id = '<%=sUserID%>';
			var a_url="http://10.10.0.10:8090/mobilelog/save?ipAddress="+ip_address+ "&loginId=" + usr_id;
			var s_data = "";
			
		    $.ajax({
			   type: 'POST',
			   url: a_url,
			   data: "{}",
			   dataType: 'text',
			   success: function( data ) {
			   		//console.log("success"); 
			   		//alert("success1");
			   },
			   error: function(xhr, status, error) {
			      //console.log(error);
			      //alert(error);
			   }
			});
		});
		
	</script>