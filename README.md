# index.html
style.css
script.js
<!DOCTYPE html>
<html>
<head>
  <title>Voxel Game</title>
  <style>body{margin:0;overflow:hidden}</style>
</head>
<body>
<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>
<script>
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, innerWidth/innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer();
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

const geometry = new THREE.BoxGeometry();
const material = new THREE.MeshBasicMaterial({ color: 0x00ff00 });

for(let x=-5;x<5;x++){
  for(let z=-5;z<5;z++){
    const cube = new THREE.Mesh(geometry, material);
    cube.position.set(x,0,z);
    scene.add(cube);
  }
}

camera.position.set(0,5,10);
camera.lookAt(0,0,0);

function animate(){
  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}
animate();
</script>
</body>
</html>
