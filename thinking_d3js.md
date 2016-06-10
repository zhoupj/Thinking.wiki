## 用d3.js画第一个有向力图    

### html    
```
<style>
.node text {
   pointer-events : none;
   font-size : 12px;
}
 .node circle {
  stroke: white;
  stroke-width: 1.5px;
  opacity: 1.0;
}

line {
  stroke: black;
  stroke-width: 1.5px;
  stroke-opacity: 1.0;
}
svg { overflow : hidden; }
</style>

 <div class="tab-pane fade  in" id="example">
        <div id="canvas">
             <svg xmlns="http://www.w3.org/2000/svg" width="100%" height="100%"></svg>
       </div>        
 </div>
 <script src="https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.17/d3.js"></script>
 <script src="xxxx/graph.js"></script>
```    

### js脚本 graph.js      

```
/*

   画出有向图


  数据格式
  data = {
          nodes: [
                  {name: 'a'},
                  {name: 'b'},
                  {name: 'c'},
                  {name: 'd'},
                  {name: 'e'},
                  {name: 'f'},
                  ],
        links: [
                  {source: 0,target: 1},
                  {source: 0,target: 2},
                  {source: 1,target: 0},
                  {source: 3,target: 0},
                  {source: 4,target: 1}
                ]
        }

*/
function drawPerfect(data,fistNodeName){


   var clickNextWayFunction=function(d){

        var circle = d3.select(this);
        
         map=new Map();
         deepTravser(data.links,d.index,map,new Array());
       


          node.transition(500).selectAll("circle")
              .style("opacity", function(o) {
                return map.get(o.name)!=null? 1.0 : 0.1 ;
              })
              .style("fill", function(o) {
                if (map.get(o.name)!=null) {
                  fillcolor = 'green';
                } else {
                  fillcolor = '#000';
                }
                return fillcolor;
              });


          link
            .transition(500)
              .style("stroke-opacity", function(o) {
                return map.get(o.source.name)!=null? 1 : 0.2;
              })
              .transition(500)
              .attr("marker-end", function(o) {
                return map.get(o.source.name)!=null? "url(#arrowhead2)" : "url(#arrowhead)";
              }).style("stroke-width", function(o) {
                return map.get(o.source.name)!=null? "2.5px" : "1.5px";
              })

          circle
            .transition(500)
              .attr("r", function(){ return 2* node_radius(d)})
              .style("fill", 'hotpink')
              .style("opacity", function(o) {
                return  0.2 ;
              })

   }

   


    var mouseOverFunction = function(d) {
      var circle = d3.select(this);
       
          node
            .transition(500).selectAll("circle")
              .style("opacity", function(o) {
                return isConnected(o, d) ? 1.0 : 0.1 ;
              })
              .style("fill", function(o) {
                if (isConnectedAsTarget(o, d) && isConnectedAsSource(o, d) ) {
                  fillcolor = 'blue';
                } else if (isConnectedAsSource(o, d)) {
                  fillcolor = 'red';
                } else if (isConnectedAsTarget(o, d)) {
                  fillcolor = 'green';
                } else if (isEqual(o, d)) {
                  fillcolor = "hotpink";
                } else {
                  fillcolor = '#000';
                }
                return fillcolor;
              });

          link
            .transition(500)
              .style("stroke-opacity", function(o) {
                return o.source === d || o.target === d ? 1 : 0.2;
              })
              .transition(500)
              .attr("marker-end", function(o) {
                return o.source === d || o.target === d ? "url(#arrowhead2)" : "url(#arrowhead)";
              }).style("stroke-width", function(o) {
                return o.source === d || o.target === d ? "2.5px" : "1.5px";
              })

          circle
            .transition(500)
              .attr("r", function(){ return 2* node_radius(d)})
              .style("fill", 'hotpink')
              .style("opacity", function(o) {
                return  0.2 ;
              })

          // svg.selectAll("marker").selectAll("path").style("opacity",1);   
    }

    var mouseOutFunction = function() {
      var circle = d3.select(this);

      node
        .transition(100);

      link
        .transition(100);

      circle
        .transition(100)
          .attr("r", node_radius);
      // svg.selectAll("marker").selectAll("path").style("opacity",0.2);   
    }

    function isConnected(a, b) {
        return isConnectedAsTarget(a, b) || isConnectedAsSource(a, b) || a.index == b.index;
    }

    function isConnectedAsSource(a, b) {
        return linkedByIndex[a.index + "," + b.index];
    }

    function isConnectedAsTarget(a, b) {
        return linkedByIndex[b.index + "," + a.index];
    }

    function isConnectedAsArrayTarget(a, arr) {
        var i=0;
        for(;i<arr.length;i++){
            if(linkedByIndex[arr[i].index+","+a.index]){
                return true;
            }
        }
        return false;
        
    }

    function isEqual(a, b) {
        return a.index == b.index;
    }

    function tick() {
      link
        .attr("x1", function(d) { return d.source.x; })
        .attr("y1", function(d) { return d.source.y; })
        .attr("x2", function(d) { return d.target.x; })
        .attr("y2", function(d) { return d.target.y; });

      node
        .attr("transform", function(d) { return "translate(" + d.x + "," + d.y + ")"; });
    }

    function node_radius(d) { 
        if(d.name==fistNodeName){
            return 20;
        }
        return 10; 
    } //Math.pow(40.0 * d.size, 1/3);

    var width = 1000;
    var height = 600;

    var nodes = data.nodes
    var links = data.links

    var svg = d3.select("#canvas svg")
                .attr("width", width)
                .attr("height", height);

    var force = d3.layout.force()
                  .nodes(nodes)
                  .links(links)
                  .charge(-3000)
                  .friction(0.6)
                  .gravity(0.6)
                  .size([width,height])
                  .start();

    var linkedByIndex = {};

    links.forEach(function(d) {
      linkedByIndex[d.source.index + "," + d.target.index] = true;
    });

   

    var link = svg.selectAll("line")
                  .data(links)
                .enter().append("line")
                .on("mousedown",function(){
                   //可以写逻辑
                })

    //拖动让点固定==========start
    var node_drag = d3.behavior.drag()
        .on("dragstart", dragstart)
        .on("drag", dragmove)
        .on("dragend", dragend);

    function dragstart(d, i) {
        force.stop() // stops the force auto positioning before you start dragging
    }

    function dragmove(d, i) {
        d.px += d3.event.dx;
        d.py += d3.event.dy;
        d.x += d3.event.dx;
        d.y += d3.event.dy; 
        tick(); // this is the key to make it work together with updating both px,py,x,y on d !
    }

    function dragend(d, i) {
        d.fixed = true; // of course set the node to fixed so the force doesn't include the node in its auto positioning stuff
        tick();
        force.resume();
    }
   //==================end
    var node = svg.selectAll(".node")
                  .data(nodes)
                .enter().append("g")
                  .attr("class", "node")
                  .call(node_drag);//force.drag

    node
      .append("circle")
      .attr("r", node_radius)
      .style("opacity", 0.2)
      .style("fill", function(){
            if(this.__data__.name=="(?)"){
                return 'red';
                return '#000'
        }
      })
      .on("mouseover", mouseOverFunction)
      .on("mouseout", mouseOutFunction)
      .on("click",clickNextWayFunction);


    node.append("text")
          .attr("dx", 12)
          .attr("dy", ".36em")
          .text(function(d) { return d.name });

    svg
      .append("marker")
      .attr("id", "arrowhead")
      .attr("refX", 6 + 7) // Controls the shift of the arrow head along the path
      .attr("refY", 2)
      .attr("markerWidth", 6)
      .attr("markerHeight", 4)
      .attr("orient", "auto")
      .append("path")
        .attr("d", "M 0,0 V 4 L6,2 Z")
        .style("opacity", 0.2)

    svg
      .append("marker")
      .attr("id", "arrowhead2")
      .attr("refX", 6 + 7) // Controls the shift of the arrow head along the path
      .attr("refY", 2)
      .attr("markerWidth", 6)
      .attr("markerHeight", 4)
      .attr("orient", "auto")
      .append("path")
        .attr("d", "M 0,0 V 4 L6,2 Z")
        .style("opacity", 1)
     

    link
      .attr("marker-end", "url(#arrowhead)")
      .style("stroke-opacity", 0.2)

    force
      .on("tick",tick);
}    
function deepTravser(links,sourceIdx,map,visit){
    
    var i=0;
    for(;i<links.length;i++){
        if(links[i].source.index==sourceIdx && visit[i]!=true){
            //console.log(links[i].source.name+"->"+links[i].target.name);
              visit[i]=true;
              map.put(links[i].source.name,links[i]);
              map.put(links[i].target.name,links[i]);
              deepTravser(links,links[i].target.index,map,visit)
        }
    }
}


//没有使用＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝
//返回随机颜色代码
function random_color() {
    var letters = '0123456789ABCDEF'.split('');
    var color = '#';
    for (var i = 0; i < 6; i++ ) {
        color += letters[Math.round(Math.random() * 15)];
    }
    return color;
}
```     
###  效果      
* 支持邻居节点高亮显示    
* 支持单击时显示下游关系     
* 支持方向    
* 支持不同关系（上游，下游，自己）不同颜色高亮     
* 支持拖动并固定到具体位置      
![dsjs有向力图](https://cloud.githubusercontent.com/assets/3953382/15887575/90baa460-2d95-11e6-94e5-b0cb6a9fac3d.png)