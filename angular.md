 // tooltips related
    angular.module('bbp_services').factory('tooltipsSvc', function(){

        var closeAll = function(tooltips){
            for(key in tooltips){
                tooltips[key] = false;
            }
        };

        var openTooltip = function(tooltips, id){
            closeAll(tooltips);
            tooltips[id] = true;
        };

        var closeTooltip = function(tooltips, id){
            tooltips[id] = false;
        };

        return {
            closeAll:closeAll,
            openTooltip:openTooltip,
            closeTooltip:closeTooltip
        };


    });