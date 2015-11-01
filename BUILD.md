JS
========================
var cache = {};


$(document).ready(function() {
        $(function() {
                $("#search").autocomplete({     
                source : function(request, response) {
                	var term          = request.term.toLowerCase(),
                    element       = this.element,
                    cache         = this.element.data('autocompleteCache') || {},
                    foundInCache  = false;
                    //validation
                    var validFormat = new RegExp('^[A-Za-z0-9]');
                    //console.log(validFormat.test(term) + term);
                    if(!validFormat.test(term)){
                    	alert("Please enter alphabet or number as first character");
                    	return;
                    	}

                $.each(cache, function(key, data){
                	
                  if (term.indexOf(key) === 0 && data.length > 0) {
                	  /*var start = new Date().getTime();*/
                    var resultsArray =new Array();
                    $.each(data, function( index, value ) {
                   		if(value.toLowerCase().startsWith(term)){
                   			resultsArray.push(value);
                   		}
                   	});
                    response(resultsArray.slice(0,10));
                    foundInCache = true;
                    /*var end = new Date().getTime();
                    var time = end - start;
                    console.log('From Execution time: ' + time);*/
                    return;
                  }                  
                });
                  if (foundInCache) return;
                $.ajax({
                        url : "SearchController",
                        type : "GET",
                        data : {
                                term : request.term.charAt(0)
                        },
                        dataType : "json",
                        success : function(data) {
                        	cache[term.charAt(0)] = data;
                            element.data('autocompleteCache', cache);
                           /* var start = new Date().getTime();*/
                              var resultsArray =new Array();
                              $.each(data, function( index, value ) {
                             		if(value.toLowerCase().startsWith(term)){
                             			resultsArray.push(value);
                         			}

                             	});
                              response(resultsArray.slice(0,10));
                              foundInCache = true;
                              /*var end = new Date().getTime();
                              var time = end - start;
                              console.log('Initial Cache Execution time: ' + time);*/
                              return;     
                        }
                });
            }
        });
    });
});


build.xml
==========================



<?xml version="1.0" encoding="UTF-8"?>
<project name="AddressValidationProj" default="war">

	<path id="compile.classpath">
		<fileset dir="WebContent/WEB-INF/lib">
			<include name="*.jar"/>
		</fileset>
	</path>
	
	<target name="init">
		<mkdir dir="build/classes"/>
		<mkdir dir="dist" />
	</target>
	
	<target name="compile" depends="init" >
		<javac destdir="build/classes" debug="true" srcdir="src">
			<classpath refid="compile.classpath"/>
		</javac>
	</target>
	
	<target name="war" depends="compile">
		<war destfile="AddressValidationProj.war" webxml="WebContent/WEB-INF/web.xml">
			<fileset dir="WebContent"/>
			<lib dir="WebContent/WEB-INF/lib"/>
			<classes dir="build/classes"/>
		</war>
	</target>
	
	<target name="clean">
		<delete dir="dist" />
		<delete dir="build" />
	</target>
	
</project>