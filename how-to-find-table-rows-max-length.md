         
        <script>

        var t = document.querySelectorAll('table');
       var len = t[0].rows.length;
       var temp ='';
       var j=0;
       var k=0;
       var min = t[0].rows[0].innerText.length;
       var max = t[0].rows[0].innerText.length;
       for (var i=0; i<len; i++) {
    
       temp= t[0].rows[i].innerText.length;
       if (temp > max)
            {
          max = temp;
		  j=i;
		// t[0].rows[j].cells[0].style.color = "green";
            }
       else if (temp < min)
            {
          min = temp;
		  k = i;
		 // t[0].rows[k].cells[0].style.color = "red";
            }
  
       }

     for (var i=0; i<len; i++) {
    
     temp= t[0].rows[i].innerText.length;
     
     if(temp==max){
     t[0].rows[i].style.color = "green";
  
       }
      }

     //t[0].rows[j].cells[0].style.color = "green";
     //t[0].rows[k].cells[0].style.color = "red";


     </script>