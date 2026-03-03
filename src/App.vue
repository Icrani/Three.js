<script setup>
import * as THREE  from 'three'
//导入轨道控制器
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls'


//创建场景
const scene = new THREE.Scene()

//创建相机
const camera = new THREE.PerspectiveCamera(
    45, //视角，同样的距离，视角越大，看到的越多，注意近大远小
    window.innerWidth / window.innerHeight, //宽高比
    0.1, //近端 近平面（最近能看到什么）
    1000 //远端 远平面（最远能看到什么）
)

//创建渲染器
const renderer = new THREE.WebGLRenderer()
renderer.setSize(window.innerWidth, window.innerHeight)
document.body.appendChild(renderer.domElement/*render.domElement是画布，添加到body上*/)

//创建几何体
const geometry = new THREE.BoxGeometry(1, 1, 1)//这是一个立方体

//创建材质
const material = new THREE.MeshBasicMaterial({ color: 0x00ff00 })

//创建网格
const cube = new THREE.Mesh(geometry, material)

//添加到场景
scene.add(cube)

//设置相机位置
camera.position.x = 1
camera.position.y = 2
camera.position.z = 5
camera.lookAt(0,0,0)

//添加坐标轴
const axesHelper = new THREE.AxesHelper( 5 )
scene.add( axesHelper )

//添加轨道控制器
const controls = new OrbitControls(camera, renderer.domElement)

//添加阻尼
controls.enableDamping = true


//添加渲染函数
function animate() {

  //更新
  controls.update()

  requestAnimationFrame(animate)
  //旋转
  cube.rotation.x += 0.01
  cube.rotation.y += 0.01

  //渲染
  renderer.render(scene, camera)
}

animate()


</script>

<template>

</template>

<style>
*{
  margin: 0;
  padding: 0;
}
canvas{
  display: block;
  width: 100vw;
  height: 100vh;
  position: fixed;
  top: 0;
  left: 0;
}
</style>
