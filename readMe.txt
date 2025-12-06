GSAP INSTALLATION - Used for 3d animations:
----------------------------------------------
npm install gsap @gsap/react


GSAP IMPORTS:
-----------------------------------------------
import { useGSAP } from "@gsap/react";
import { gsap } from "gsap";

GSAP METHODS:
-----------------------------------------------
1. to: Changes from current state to final state
	useGSAP(() => {
		gsap.to('#red-box',{
			x:250,
			repeat:-1,
			yoyo:true,
			rotation:360,
			duration:2,
			ease:'power1.out'	
		}
	},[])
2. from:Changes from final state to current state
	useGSAP(() => {
		gsap.from('#red-box',{
			x:250,
			repeat:-1,
			yoyo:true,
			rotation:360,
			duration:2,
			ease:'power1.inout'	
		}
	},[])
3. fromTo: Animates element from a new state to new state
	useGSAP(() => {
		gsap.fromTo('#red-box',{
			x:0,
			rotation:0,
			borderRadius:'0%'
		},
		{
			x:250,
			repeat:-1,
			yoyo:true,
			borderRAdius:'100%'
			rotation:360,
			duration:2,
			ease:'bounce.out'	
		}
	},[])

4. timeline: Used to create timelines for multiple animations
	useGSAP(() => {
		gsap.fromTo('#red-box',{
			x:0,
			rotation:0,
			borderRadius:'0%'
		},
		{
			x:250,
			repeat:-1,
			yoyo:true,
			borderRAdius:'100%'
			rotation:360,
			duration:2,
			ease:'bounce.out'	
		}
	},[])


3JS INSTALLATION - Used for 3d animations:
----------------------------------------------
npm install three @react-three/drei @react-three/fiber