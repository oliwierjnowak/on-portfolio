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

    function getClosestPolygon(x, y, polygonArr) {
        let best = null;
        let bestZ = -Infinity;

        for (let i = 0; i < polygonArr.length; i++) {
            const z = getZ(x, y, polygonArr[i]);
            if (z === null) continue;

            if (z > bestZ) {
            bestZ = z;
            best = polygonArr[i];
            }
        }
        return best;
    }


    function getZ(x, y, polygon) {
        const a = polygon.p1, b = polygon.p2, c = polygon.p3;
        const u1 = b.x - a.x, u2 = b.y - a.y, u3 = b.z - a.z;
        const v1 = c.x - a.x, v2 = c.y - a.y, v3 = c.z - a.z;

        const X = x - a.x, Y = y - a.y;
        const delta = u1 * v2 - u2 * v1;

        if (Math.abs(delta) < 1e-9) return null;

        const u = (X * v2 - Y * v1) / delta;
        const v = (u1 * Y - u2 * X) / delta;

        if (u < 0 || v < 0 || u + v > 1) return null;

        return a.z + u * u3 + v * v3;
    }
    

    function init(){
        colors = new Array(400).fill("bg-red-500");
    }

    function render() {
        for (let row = 0; row < 20; row++) {
            const y = 1 - (2 * row) / 19;      // 1 .. -1
            for (let col = 0; col < 20; col++) {
            const x = -1 + (2 * col) / 19;   // -1 .. 1
            const id = row * 20 + col;

            const pol = getClosestPolygon(x, y, q.polygons);
            colors[id] = pol ? pol.color : "bg-blue-500";
            }
        }
    }
const angle = 10*Math.PI / 1800;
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
        await sleep(100);
    }
    }

    loop();
</script>