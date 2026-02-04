<h1>hello world</h1>
<div class="flex items-center justify-center min-h-screen">
    <div class="grid grid-cols-[repeat(20,20px)] grid-rows-[repeat(20,20px)] gap-0.5">
   
    {#each Array(totalCells) as _, i}
        <div
        id={"pixel-" + i}
        class="w-5 h-5 {colors[i]} border border-gray-200"
        ></div>
    {/each}
    </div>
</div>


<script >
    import {qube} from '../../lib/geometry'
    const gridSize = 20;
    const totalCells = gridSize * gridSize;
    var colors = [];
    var q = qube

    function getIdOfPoint(x,y){
        return (19/2)*x - 190*y + 399/2
    }

    function getClosestPolygon(x, y, polygonArr){

        let min = null;
         
        let i = 0;
        while(i != polygonArr.length){
            // get z for bayecentric coordinates
            var b = getZ(x, y, polygonArr[i])
            if(b > -100 && b < 100){
                min = polygonArr[i]
            }
            
            i++;
        }
        return min
    }


    function getZ(x, y, polygon){
        // p2 = b p3 = c p1= a
        var a = polygon.p1
        var b = polygon.p2
        var c = polygon.p3
        var u1 = b.x - a.x
        var u2 = b.y - a.y
        var u3 = b.z - a.z
        
        var v1 = c.x - a.x
        var v2 = c.y - a.y
        var v3 = c.z - a.z

        var X = x - a.x
        var Y = y - a.y

        var delta = u1*v2 - u2*v1

        var u= (X*v2 - Y*v1)/delta
        var v = (u1*Y-u2*X)/delta

        if(u < 0 || v < 0 || u+v > 1 || delta == 0){
            return -100
        }
        var z =  a.z + u*u3 + v*v3
        return z 
    }
    

    function init(){
        colors = new Array(400).fill("bg-red-500");
    }

    function render(){


        var x = -1;
        while(x <= 1.05){
            var y = -1
            while(y <= 1.05){
                var pol = getClosestPolygon(x, y, q.polygons)
                var id = toId(x,y)
                 console.log(pol)
                if(pol != null){
                   
                    colors[id] = pol.color
                }else{
                    colors[id] = "bg-blue-500"
                }
                y+= 0.05;
               
            }

            x  += 0.05;
        }
       
    }
const angle = Math.PI / 1800;
    function clamp(n, lo, hi) {
    return Math.max(lo, Math.min(hi, n));
    }
    function toId(x, y) {
        const col = clamp(Math.round(((x + 1) / 2) * (gridSize - 1)), 0, gridSize - 1);
        const row = clamp(Math.ceil(((1 - y) / 2) * (gridSize - 1)), 0, gridSize - 1);
        return row * gridSize + col;
    }

    function rotX(p, theta){
        const c = Math.cos(theta), s = Math.sin(theta);
        return { x: p.x, y: p.y * c - p.z * s, z: p.y * s + p.z * c };
    }
    function rotY(p, theta) {
        const c = Math.cos(theta), s = Math.sin(theta);
        return { x: p.x * c + p.z * s, y: p.y, z: -p.x * s + p.z * c };
    }
    function rotate(){
        qube.polygons = qube.polygons.map(tri => ({
            ...tri,
            p1: rotX(tri.p1, angle),
            p2: rotX(tri.p2, angle),
            p3: rotX(tri.p3, angle),
        }));
    }
    function rotate2(){
        qube.polygons = qube.polygons.map(tri => ({
            ...tri,
            p1: rotY(tri.p1, angle),
            p2: rotY(tri.p2, angle),
            p3: rotY(tri.p3, angle),
        }));
    }
    init();
    

    const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

    async function loop() {
    while (true) {
        render();
        rotate();
        rotate2()
        await sleep(1000);
    }
    }

    loop();
</script>