
<!DOCTYPE html>
<html>
<head>
<title>BMW M4 3D</title>
<style>
body { margin:0; overflow:hidden; background:#111; }
#info {
 position:absolute; top:15px; left:15px;
 color:white; font:20px Arial;
}
</style>
</head>
<body>
<div id="info">BMW M4 | 3D SHOWROOM</div>

<script type="module">
import * as THREE from
'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';
import { OrbitControls } from
'https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/controls/OrbitControls.js';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x171a20);

const camera = new THREE.PerspectiveCamera(
45, innerWidth/innerHeight, 0.1, 100
);
camera.position.set(7,5,9);

const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);

const controls = new OrbitControls(camera,renderer.domElement);
controls.enableDamping = true;

scene.add(new THREE.HemisphereLight(0xffffff,0x444455,2));

const light = new THREE.DirectionalLight(0xffffff,3);
light.position.set(5,10,5);
light.castShadow = true;
scene.add(light);

const car = new THREE.Group();

function box(w,h,d,x,y,z,color,metal=0){
 const mesh = new THREE.Mesh(
  new THREE.BoxGeometry(w,h,d),
  new THREE.MeshStandardMaterial({
   color, metalness:metal, roughness:0.3
  })
 );
 mesh.position.set(x,y,z);
 mesh.castShadow=true;
 mesh.receiveShadow=true;
 car.add(mesh);
 return mesh;
}

// Main body
box(2.2,0.55,4.8,0,0.85,0,0x0879df,0.65);

// Hood
box(2.1,0.18,1.5,0,1.15,1.55,0x0879df,0.65);

// Rear section
box(2.1,0.22,1.3,0,1.15,-1.65,0x0879df,0.65);

// Roof and cabin
box(1.65,0.75,2.15,0,1.65,-0.15,0x101820);

// Windows
const glass = new THREE.MeshStandardMaterial({
 color:0x263f55,metalness:0.4,roughness:0.15
});

function windowPart(w,h,d,x,y,z){
 const m = new THREE.Mesh(
  new THREE.BoxGeometry(w,h,d),glass
 );
 m.position.set(x,y,z);
 car.add(m);
}
windowPart(1.72,0.48,0.08,0,1.78,0.95);
windowPart(1.72,0.48,0.08,0,1.78,-1.25);

// Front grille
box(0.8,0.48,0.12,0,0.92,2.43,0x080808);
box(0.22,0.4,0.14,-0.32,0.95,2.51,0xaaaaaa);
box(0.22,0.4,0.14,0.32,0.95,2.51,0xaaaaaa);

// Headlights
for(const x of [-0.82,0.82]){
 box(0.48,0.17,0.12,x,1.08,2.43,0xcceeff);
}

// Rear lights
for(const x of [-0.82,0.82]){
 box(0.48,0.16,0.12,x,1.12,-2.43,0xff1010);
}

// Wheels
const rubber = new THREE.MeshStandardMaterial({
 color:0x111111,roughness:0.85
});
const rim = new THREE.MeshStandardMaterial({
 color:0xbfc6ce,metalness:0.9,roughness:0.2
});

for(const x of [-1.12,1.12]){
 for(const z of [-1.55,1.55]){
  const wheel = new THREE.Mesh(
   new THREE.CylinderGeometry(0.55,0.55,0.28,48),
   rubber
  );
  wheel.rotation.z=Math.PI/2;
  wheel.position.set(x,0.58,z);
  wheel.castShadow=true;
  car.add(wheel);

  const hub = new THREE.Mesh(
   new THREE.CylinderGeometry(0.29,0.29,0.3,32),
   rim
  );
  hub.rotation.z=Math.PI/2;
  hub.position.set(x*1.01,0.58,z);
  car.add(hub);
 }
}

// Side mirrors
box(0.28,0.18,0.4,-1.15,1.65,0.65,0x0879df);
box(0.28,0.18,0.4,1.15,1.65,0.65,0x0879df);

// Spoiler
box(1.8,0.08,0.3,0,1.75,-2.25,0x080808);

// Ground
const ground = new THREE.Mesh(
 new THREE.PlaneGeometry(200,200),
 new THREE.MeshStandardMaterial({color:0x25282d})
);
ground.rotation.x=-Math.PI/2;
ground.position.y=-0.02;
ground.receiveShadow=true;
scene.add(ground);

scene.add(car);

function animate(){
 requestAnimationFrame(animate);
 controls.update();
 renderer.render(scene,camera);
}
animate();

window.addEventListener('resize',()=>{
 camera.aspect=innerWidth/innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
