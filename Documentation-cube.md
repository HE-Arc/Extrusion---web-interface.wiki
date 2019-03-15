# documentation cube

## ledstrip
### demi cube
- selon x: 8*7=56 ledstrips
- selon y: 6*9=54 ledstrips
- ailes: 10*2=24 ledstrips
------
total: 134 ledstrips

## cube 
cube= 134*2= 268 ledstrips.

Dans le cube reel, il y a 2 univers qui ont une panne physique. (4b / 8b).
 
## Premier système de coordonnées
[[img/cube3.PNG]]

## Réseau local cube
[[img/network.PNG]]

## mappage des leds

 ```json
                {"axis_x": 0 , "axis_y": 7 , "universe": 34 ,"channel": 487 },
		{"axis_x": 0 , "axis_y": 9 , "universe": 35 ,"channel": 58 },
		{"axis_x": 0 , "axis_y": 11 , "universe": 35 ,"channel": 139 },
		{"axis_x": 0 , "axis_y": 13 , "universe": 35 ,"channel": 220 },
		{"axis_x": 0 , "axis_y": 15 , "universe": 35 ,"channel": 301 },
		{"axis_x": 0 , "axis_y": 17 , "universe": 35 ,"channel": 382 },
		{"axis_x": 1 , "axis_y": 6 , "universe": 43 ,"channel": 220 },
		{"axis_x": 1 , "axis_y": 8 , "universe": 39 ,"channel": 382 },
		{"axis_x": 1 , "axis_y": 10 , "universe": 38 ,"channel": 325 },
		{"axis_x": 1 , "axis_y": 12 , "universe": 38 ,"channel": 244 },
		{"axis_x": 1 , "axis_y": 14 , "universe": 37 ,"channel": 382 },
		{"axis_x": 1 , "axis_y": 16 , "universe": 36 ,"channel": 325 },
		{"axis_x": 1 , "axis_y": 18 , "universe": 36 ,"channel": 244 },
		{"axis_x": 2 , "axis_y": 5 , "universe": 44 ,"channel": 244 },
		{"axis_x": 2 , "axis_y": 7 , "universe": 34 ,"channel": 406 },
		{"axis_x": 2 , "axis_y": 9 , "universe": 34 ,"channel": 325 },
		{"axis_x": 2 , "axis_y": 11 , "universe": 34 ,"channel": 244 },
		{"axis_x": 2 , "axis_y": 13 , "universe": 34 ,"channel": 163 },
		{"axis_x": 2 , "axis_y": 15 , "universe": 34 ,"channel": 82 },
		{"axis_x": 2 , "axis_y": 17 , "universe": 34 ,"channel": 1 },
		{"axis_x": 2 , "axis_y": 19 , "universe": 46 ,"channel": 244 },
		{"axis_x": 3 , "axis_y": 4 , "universe": 44 ,"channel": 163 },
		{"axis_x": 3 , "axis_y": 6 , "universe": 43 ,"channel": 139 },
		{"axis_x": 3 , "axis_y": 8 , "universe": 39 ,"channel": 301 },
		{"axis_x": 3 , "axis_y": 10 , "universe": 38 ,"channel": 406 },
		{"axis_x": 3 , "axis_y": 12 , "universe": 38 ,"channel": 163 },
		{"axis_x": 3 , "axis_y": 14 , "universe": 37 ,"channel": 301 },
		{"axis_x": 3 , "axis_y": 16 , "universe": 36 ,"channel": 406 },
		{"axis_x": 3 , "axis_y": 18 , "universe": 36 ,"channel": 163 },
		{"axis_x": 3 , "axis_y": 20 , "universe": 46 ,"channel": 163 },
		{"axis_x": 4 , "axis_y": 3 , "universe": 44 ,"channel": 406 },
		{"axis_x": 4 , "axis_y": 5 , "universe": 44 ,"channel": 325 },
		{"axis_x": 4 , "axis_y": 7 , "universe": 32 ,"channel": 487 },
		{"axis_x": 4 , "axis_y": 9 , "universe": 33 ,"channel": 58 },
		{"axis_x": 4 , "axis_y": 11 , "universe": 33 ,"channel": 139 },
		{"axis_x": 4 , "axis_y": 13 , "universe": 33 ,"channel": 220 },
		{"axis_x": 4 , "axis_y": 15 , "universe": 33 ,"channel": 301 },
		{"axis_x": 4 , "axis_y": 17 , "universe": 33 ,"channel": 382 },
		{"axis_x": 4 , "axis_y": 19 , "universe": 46 ,"channel": 325 },
		{"axis_x": 4 , "axis_y": 21 , "universe": 46 ,"channel": 406 },
		{"axis_x": 5 , "axis_y": 2 , "universe": 44 ,"channel": 487 },
		{"axis_x": 5 , "axis_y": 4 , "universe": 44 ,"channel": 82 },
		{"axis_x": 5 , "axis_y": 6 , "universe": 43 ,"channel": 58 },
		{"axis_x": 5 , "axis_y": 8 , "universe": 39 ,"channel": 220 },
		{"axis_x": 5 , "axis_y": 10 , "universe": 38 ,"channel": 487 },
		{"axis_x": 5 , "axis_y": 12 , "universe": 38 ,"channel": 82 },
		{"axis_x": 5 , "axis_y": 14 , "universe": 37 ,"channel": 220 },
		{"axis_x": 5 , "axis_y": 16 , "universe": 36 ,"channel": 487 },
		{"axis_x": 5 , "axis_y": 18 , "universe": 36 ,"channel": 82 },
		{"axis_x": 5 , "axis_y": 20 , "universe": 46 ,"channel": 82 },
		{"axis_x": 5 , "axis_y": 22 , "universe": 46 ,"channel": 487 },
		{"axis_x": 6 , "axis_y": 1 , "universe": 45 ,"channel": 220 },
		{"axis_x": 6 , "axis_y": 3 , "universe": 45 ,"channel": 301 },
		{"axis_x": 6 , "axis_y": 5 , "universe": 45 ,"channel": 382 },
		{"axis_x": 6 , "axis_y": 7 , "universe": 32 ,"channel": 406 },
		{"axis_x": 6 , "axis_y": 9 , "universe": 32 ,"channel": 325 },
		{"axis_x": 6 , "axis_y": 11 , "universe": 32 ,"channel": 244 },
		{"axis_x": 6 , "axis_y": 13 , "universe": 32 ,"channel": 163 },
		{"axis_x": 6 , "axis_y": 15 , "universe": 32 ,"channel": 82 },
		{"axis_x": 6 , "axis_y": 17 , "universe": 32 ,"channel": 1 },
		{"axis_x": 6 , "axis_y": 19 , "universe": 47 ,"channel": 382 },
		{"axis_x": 6 , "axis_y": 21 , "universe": 47 ,"channel": 301 },
		{"axis_x": 6 , "axis_y": 23 , "universe": 47 ,"channel": 220 },
		{"axis_x": 7 , "axis_y": 0 , "universe": 45 ,"channel": 139 },
		{"axis_x": 7 , "axis_y": 2 , "universe": 45 ,"channel": 58 },
		{"axis_x": 7 , "axis_y": 4 , "universe": 44 ,"channel": 1 },
		{"axis_x": 7 , "axis_y": 6 , "universe": 42 ,"channel": 487 },
		{"axis_x": 7 , "axis_y": 8 , "universe": 39 ,"channel": 139 },
		{"axis_x": 7 , "axis_y": 10 , "universe": 39 ,"channel": 58 },
		{"axis_x": 7 , "axis_y": 12 , "universe": 38 ,"channel": 1 },
		{"axis_x": 7 , "axis_y": 14 , "universe": 37 ,"channel": 139 },
		{"axis_x": 7 , "axis_y": 16 , "universe": 37 ,"channel": 58 },
		{"axis_x": 7 , "axis_y": 18 , "universe": 36 ,"channel": 1 },
		{"axis_x": 7 , "axis_y": 20 , "universe": 46 ,"channel": 1 },
		{"axis_x": 7 , "axis_y": 22 , "universe": 47 ,"channel": 58 },
		{"axis_x": 7 , "axis_y": 24 , "universe": 47 ,"channel": 139 },
		{"axis_x": 8 , "axis_y": 7 , "universe": 42 ,"channel": 406 },
		{"axis_x": 8 , "axis_y": 9 , "universe": 42 ,"channel": 325 },
		{"axis_x": 8 , "axis_y": 11 , "universe": 42 ,"channel": 244 },
		{"axis_x": 8 , "axis_y": 13 , "universe": 42 ,"channel": 163 },
		{"axis_x": 8 , "axis_y": 15 , "universe": 42 ,"channel": 82 },
		{"axis_x": 8 , "axis_y": 17 , "universe": 42 ,"channel": 1 },
		{"axis_x": 9 , "axis_y": 6 , "universe": 41 ,"channel": 220 },
		{"axis_x": 9 , "axis_y": 8 , "universe": 31 ,"channel": 139 },
		{"axis_x": 9 , "axis_y": 10 , "universe": 31 ,"channel": 58 },
		{"axis_x": 9 , "axis_y": 12 , "universe": 30 ,"channel": 1 },
		{"axis_x": 9 , "axis_y": 14 , "universe": 29 ,"channel": 139 },
		{"axis_x": 9 , "axis_y": 16 , "universe": 29 ,"channel": 58 },
		{"axis_x": 9 , "axis_y": 18 , "universe": 28 ,"channel": 1 },
		{"axis_x": 10 , "axis_y": 7 , "universe": 26 ,"channel": 406 },
		{"axis_x": 10 , "axis_y": 9 , "universe": 26 ,"channel": 325 },
		{"axis_x": 10 , "axis_y": 11 , "universe": 26 ,"channel": 244 },
		{"axis_x": 10 , "axis_y": 13 , "universe": 26 ,"channel": 163 },
		{"axis_x": 10 , "axis_y": 15 , "universe": 26 ,"channel": 82 },
		{"axis_x": 10 , "axis_y": 17 , "universe": 26 ,"channel": 1 },
		{"axis_x": 11 , "axis_y": 6 , "universe": 41 ,"channel": 139 },
		{"axis_x": 11 , "axis_y": 8 , "universe": 31 ,"channel": 220 },
		{"axis_x": 11 , "axis_y": 10 , "universe": 30 ,"channel": 487 },
		{"axis_x": 11 , "axis_y": 12 , "universe": 30 ,"channel": 82 },
		{"axis_x": 11 , "axis_y": 14 , "universe": 29 ,"channel": 220 },
		{"axis_x": 11 , "axis_y": 16 , "universe": 28 ,"channel": 487 },
		{"axis_x": 11 , "axis_y": 18 , "universe": 28 ,"channel": 82 },
		{"axis_x": 12 , "axis_y": 7 , "universe": 24 ,"channel": 487 },
		{"axis_x": 12 , "axis_y": 9 , "universe": 25 ,"channel": 58 },
		{"axis_x": 12 , "axis_y": 11 , "universe": 25 ,"channel": 139 },
		{"axis_x": 12 , "axis_y": 13 , "universe": 25 ,"channel": 220 },
		{"axis_x": 12 , "axis_y": 15 , "universe": 25 ,"channel": 301 },
		{"axis_x": 12 , "axis_y": 17 , "universe": 25 ,"channel": 382 },
		{"axis_x": 13 , "axis_y": 18 , "universe": 41 ,"channel": 58 },
		{"axis_x": 13 , "axis_y": 6 , "universe": 31 ,"channel": 301 },
		{"axis_x": 13 , "axis_y": 8 , "universe": 30 ,"channel": 406 },
		{"axis_x": 13 , "axis_y": 10 , "universe": 30 ,"channel": 163 },
		{"axis_x": 13 , "axis_y": 12 , "universe": 29 ,"channel": 301 },
		{"axis_x": 13 , "axis_y": 14 , "universe": 28 ,"channel": 406 },
		{"axis_x": 13 , "axis_y": 16 , "universe": 28 ,"channel": 163 },
		{"axis_x": 14 , "axis_y": 7 , "universe": 24 ,"channel": 406 },
		{"axis_x": 14 , "axis_y": 9 , "universe": 24 ,"channel": 325 },
		{"axis_x": 14 , "axis_y": 11 , "universe": 24 ,"channel": 244 },
		{"axis_x": 14 , "axis_y": 13 , "universe": 24 ,"channel": 163 },
		{"axis_x": 14 , "axis_y": 15 , "universe": 24 ,"channel": 82 },
		{"axis_x": 14 , "axis_y": 17 , "universe": 24 ,"channel": 1 },
		{"axis_x": 15 , "axis_y": 6 , "universe": 40 ,"channel": 487 },
		{"axis_x": 15 , "axis_y": 8 , "universe": 31 ,"channel": 382 },
		{"axis_x": 15 , "axis_y": 10 , "universe": 30 ,"channel": 325 },
		{"axis_x": 15 , "axis_y": 12 , "universe": 30 ,"channel": 244 },
		{"axis_x": 15 , "axis_y": 14 , "universe": 29 ,"channel": 382 },
		{"axis_x": 15 , "axis_y": 16 , "universe": 28 ,"channel": 325 },
		{"axis_x": 15 , "axis_y": 18 , "universe": 28 ,"channel": 244 },
		{"axis_x": 16 , "axis_y": 7 , "universe": 40 ,"channel": 406 },
		{"axis_x": 16 , "axis_y": 9 , "universe": 40 ,"channel": 325 },
		{"axis_x": 16 , "axis_y": 11 , "universe": 40 ,"channel": 244 },
		{"axis_x": 16 , "axis_y": 13 , "universe": 40 ,"channel": 163 },
		{"axis_x": 16 , "axis_y": 15 , "universe": 40 ,"channel": 82 },
		{"axis_x": 16 , "axis_y": 17 , "universe": 40 ,"channel": 1 },
		{"axis_x": 18 , "axis_y": 7 , "universe": 10 ,"channel": 487 },
		{"axis_x": 18 , "axis_y": 9 , "universe": 11 ,"channel": 58 },
		{"axis_x": 18 , "axis_y": 11 , "universe": 11 ,"channel": 139 },
		{"axis_x": 18 , "axis_y": 13 , "universe": 11 ,"channel": 220 },
		{"axis_x": 18 , "axis_y": 15 , "universe": 11 ,"channel": 301 },
		{"axis_x": 18 , "axis_y": 17 , "universe": 11 ,"channel": 382 },
		{"axis_x": 19 , "axis_y": 6 , "universe": 19 ,"channel": 220 },
		{"axis_x": 19 , "axis_y": 8 , "universe": 15 ,"channel": 382 },
		{"axis_x": 19 , "axis_y": 10 , "universe": 14 ,"channel": 325 },
		{"axis_x": 19 , "axis_y": 12 , "universe": 14 ,"channel": 244 },
		{"axis_x": 19 , "axis_y": 14 , "universe": 13 ,"channel": 382 },
		{"axis_x": 19 , "axis_y": 16 , "universe": 12 ,"channel": 325 },
		{"axis_x": 19 , "axis_y": 18 , "universe": 12 ,"channel": 244 },
		{"axis_x": 20 , "axis_y": 5 , "universe": 20 ,"channel": 244 },
		{"axis_x": 20 , "axis_y": 7 , "universe": 10 ,"channel": 406 },
		{"axis_x": 20 , "axis_y": 9 , "universe": 10 ,"channel": 325 },
		{"axis_x": 20 , "axis_y": 11 , "universe": 10 ,"channel": 244 },
		{"axis_x": 20 , "axis_y": 13 , "universe": 10 ,"channel": 163 },
		{"axis_x": 20 , "axis_y": 15 , "universe": 10 ,"channel": 82 },
		{"axis_x": 20 , "axis_y": 17 , "universe": 10 ,"channel": 1 },
		{"axis_x": 20 , "axis_y": 19 , "universe": 22 ,"channel": 244 },
		{"axis_x": 21 , "axis_y": 4 , "universe": 20 ,"channel": 163 },
		{"axis_x": 21 , "axis_y": 6 , "universe": 19 ,"channel": 139 },
		{"axis_x": 21 , "axis_y": 8 , "universe": 15 ,"channel": 301 },
		{"axis_x": 21 , "axis_y": 10 , "universe": 14 ,"channel": 406 },
		{"axis_x": 21 , "axis_y": 12 , "universe": 14 ,"channel": 163 },
		{"axis_x": 21 , "axis_y": 14 , "universe": 313 ,"channel": 301 },
		{"axis_x": 21 , "axis_y": 16 , "universe": 12 ,"channel": 406 },
		{"axis_x": 21 , "axis_y": 18 , "universe": 12 ,"channel": 163 },
		{"axis_x": 21 , "axis_y": 20 , "universe": 22 ,"channel": 163 },
		{"axis_x": 22 , "axis_y": 3 , "universe": 20 ,"channel": 406 },
		{"axis_x": 22 , "axis_y": 5 , "universe": 20 ,"channel": 325 },
		{"axis_x": 22 , "axis_y": 7 , "universe": 8 ,"channel": 487 },
		{"axis_x": 22 , "axis_y": 9 , "universe": 9 ,"channel": 58 },
		{"axis_x": 22 , "axis_y": 11 , "universe": 9 ,"channel": 139 },
		{"axis_x": 22 , "axis_y": 13 , "universe": 9 ,"channel": 220 },
		{"axis_x": 22 , "axis_y": 15 , "universe": 9 ,"channel": 301 },
		{"axis_x": 22 , "axis_y": 17 , "universe": 9 ,"channel": 382 },
		{"axis_x": 22 , "axis_y": 19 , "universe": 22 ,"channel": 325 },
		{"axis_x": 22 , "axis_y": 21 , "universe": 22 ,"channel": 406 },
		{"axis_x": 23 , "axis_y": 2 , "universe": 20 ,"channel": 487 },
		{"axis_x": 23 , "axis_y": 4 , "universe": 20 ,"channel": 82 },
		{"axis_x": 23 , "axis_y": 6 , "universe": 19 ,"channel": 58 },
		{"axis_x": 23 , "axis_y": 8 , "universe": 15 ,"channel": 220 },
		{"axis_x": 23 , "axis_y": 10 , "universe": 14 ,"channel": 487 },
		{"axis_x": 23 , "axis_y": 12 , "universe": 14 ,"channel": 82 },
		{"axis_x": 23 , "axis_y": 14 , "universe": 13 ,"channel": 220 },
		{"axis_x": 23 , "axis_y": 16 , "universe": 12 ,"channel": 487 },
		{"axis_x": 23 , "axis_y": 18 , "universe": 12 ,"channel": 82 },
		{"axis_x": 23 , "axis_y": 20 , "universe": 22 ,"channel": 82 },
		{"axis_x": 23 , "axis_y": 22 , "universe": 22 ,"channel": 487 },
		{"axis_x": 24 , "axis_y": 1 , "universe": 21 ,"channel": 220 },
		{"axis_x": 24 , "axis_y": 3 , "universe": 21 ,"channel": 301 },
		{"axis_x": 24 , "axis_y": 5 , "universe": 21 ,"channel": 382 },
		{"axis_x": 24 , "axis_y": 7 , "universe": 8 ,"channel": 406 },
		{"axis_x": 24 , "axis_y": 9 , "universe": 8 ,"channel": 325 },
		{"axis_x": 24 , "axis_y": 11 , "universe": 8 ,"channel": 244 },
		{"axis_x": 24 , "axis_y": 13 , "universe": 8 ,"channel": 163 },
		{"axis_x": 24 , "axis_y": 15 , "universe": 8 ,"channel": 82 },
		{"axis_x": 24 , "axis_y": 17 , "universe": 8 ,"channel": 1 },
		{"axis_x": 24 , "axis_y": 19 , "universe": 23 ,"channel": 382 },
		{"axis_x": 24 , "axis_y": 21 , "universe": 23 ,"channel": 301 },
		{"axis_x": 24 , "axis_y": 23 , "universe": 23 ,"channel": 220 },
		{"axis_x": 25 , "axis_y": 0 , "universe": 21 ,"channel": 139 },
		{"axis_x": 25 , "axis_y": 2 , "universe": 21 ,"channel": 58 },
		{"axis_x": 25 , "axis_y": 4 , "universe": 20 ,"channel": 1 },
		{"axis_x": 25 , "axis_y": 6 , "universe": 18 ,"channel": 487 },
		{"axis_x": 25 , "axis_y": 8 , "universe": 15 ,"channel": 139 },
		{"axis_x": 25 , "axis_y": 10 , "universe": 15 ,"channel": 58 },
		{"axis_x": 25 , "axis_y": 12 , "universe": 14 ,"channel": 1 },
		{"axis_x": 25 , "axis_y": 14 , "universe": 13 ,"channel": 139 },
		{"axis_x": 25 , "axis_y": 16 , "universe": 13 ,"channel": 58 },
		{"axis_x": 25 , "axis_y": 18 , "universe": 12 ,"channel": 1 },
		{"axis_x": 25 , "axis_y": 20 , "universe": 22 ,"channel": 1 },
		{"axis_x": 25 , "axis_y": 22 , "universe": 23 ,"channel": 58 },
		{"axis_x": 25 , "axis_y": 24 , "universe": 23 ,"channel": 139 },
		{"axis_x": 26 , "axis_y": 7 , "universe": 18 ,"channel": 406 },
		{"axis_x": 26 , "axis_y": 9 , "universe": 18 ,"channel": 325 },
		{"axis_x": 26 , "axis_y": 11 , "universe": 18 ,"channel": 244 },
		{"axis_x": 26 , "axis_y": 13 , "universe": 18 ,"channel": 163 },
		{"axis_x": 26 , "axis_y": 15 , "universe": 18 ,"channel": 82 },
		{"axis_x": 26 , "axis_y": 17 , "universe": 18 ,"channel": 1 },
		{"axis_x": 27 , "axis_y": 6 , "universe": 17 ,"channel": 220 },
		{"axis_x": 27 , "axis_y": 8 , "universe": 7 ,"channel": 139 },
		{"axis_x": 27 , "axis_y": 10 , "universe": 7 ,"channel": 58 },
		{"axis_x": 27 , "axis_y": 12 , "universe": 6 ,"channel": 1 },
		{"axis_x": 27 , "axis_y": 14 , "universe": 5 ,"channel": 139 },
		{"axis_x": 27 , "axis_y": 16 , "universe": 5 ,"channel": 58 },
		{"axis_x": 27 , "axis_y": 18 , "universe": 4 ,"channel": 1 },
		{"axis_x": 28 , "axis_y": 7 , "universe": 2 ,"channel": 382 },
		{"axis_x": 28 , "axis_y": 9 , "universe": 2 ,"channel": 325 },
		{"axis_x": 28 , "axis_y": 11 , "universe": 2 ,"channel": 244 },
		{"axis_x": 28 , "axis_y": 13 , "universe": 2 ,"channel": 163 },
		{"axis_x": 28 , "axis_y": 15 , "universe": 2 ,"channel": 82 },
		{"axis_x": 28 , "axis_y": 17 , "universe": 2 ,"channel": 1 },
		{"axis_x": 29 , "axis_y": 6 , "universe": 17 ,"channel": 139 },
		{"axis_x": 29 , "axis_y": 8 , "universe": 7 ,"channel": 220 },
		{"axis_x": 29 , "axis_y": 10 , "universe": 6 ,"channel": 487 },
		{"axis_x": 29 , "axis_y": 12 , "universe": 6 ,"channel": 82 },
		{"axis_x": 29 , "axis_y": 14 , "universe": 5 ,"channel": 220 },
		{"axis_x": 29 , "axis_y": 16 , "universe": 4 ,"channel": 487 },
		{"axis_x": 29 , "axis_y": 18 , "universe": 4 ,"channel": 82 },
		{"axis_x": 30 , "axis_y": 7 , "universe": 0 ,"channel": 486 },
		{"axis_x": 30 , "axis_y": 9 , "universe": 1 ,"channel": 55 },
		{"axis_x": 30 , "axis_y": 11 , "universe": 1 ,"channel": 136 },
		{"axis_x": 30 , "axis_y": 13 , "universe": 1 ,"channel": 217 },
		{"axis_x": 30 , "axis_y": 15 , "universe": 1 ,"channel": 298 },
		{"axis_x": 30 , "axis_y": 17 , "universe": 1 ,"channel": 379 },
		{"axis_x": 31 , "axis_y": 18 , "universe": 17 ,"channel": 58 },
		{"axis_x": 31 , "axis_y": 6 , "universe": 7 ,"channel": 301 },
		{"axis_x": 31 , "axis_y": 8 , "universe": 6 ,"channel": 406 },
		{"axis_x": 31 , "axis_y": 10 , "universe": 6 ,"channel": 163 },
		{"axis_x": 31 , "axis_y": 12 , "universe": 5 ,"channel": 301 },
		{"axis_x": 31 , "axis_y": 14 , "universe": 4 ,"channel": 406 },
		{"axis_x": 31 , "axis_y": 16 , "universe": 4 ,"channel": 163 },
		{"axis_x": 32 , "axis_y": 7 , "universe": 0 ,"channel": 406 },
		{"axis_x": 32 , "axis_y": 9 , "universe": 0 ,"channel": 325 },
		{"axis_x": 32 , "axis_y": 11 , "universe": 0 ,"channel": 244 },
		{"axis_x": 32 , "axis_y": 13 , "universe": 0 ,"channel": 163 },
		{"axis_x": 32 , "axis_y": 15 , "universe": 0 ,"channel": 82 },
		{"axis_x": 32 , "axis_y": 17 , "universe": 0 ,"channel": 1 },
		{"axis_x": 33 , "axis_y": 6 , "universe": 16 ,"channel": 487 },
		{"axis_x": 33 , "axis_y": 8 , "universe": 7 ,"channel": 382 },
		{"axis_x": 33 , "axis_y": 10 , "universe": 6 ,"channel": 325 },
		{"axis_x": 33 , "axis_y": 12 , "universe": 6 ,"channel": 244 },
		{"axis_x": 33 , "axis_y": 14 , "universe": 5 ,"channel": 382 },
		{"axis_x": 33 , "axis_y": 16 , "universe": 4 ,"channel": 325 },
		{"axis_x": 33 , "axis_y": 18 , "universe": 4 ,"channel": 244 },
		{"axis_x": 34 , "axis_y": 7 , "universe": 16 ,"channel": 406 },
		{"axis_x": 34 , "axis_y": 9 , "universe": 16 ,"channel": 325 },
		{"axis_x": 34 , "axis_y": 11 , "universe": 16 ,"channel": 244 },
		{"axis_x": 34 , "axis_y": 13 , "universe": 16 ,"channel": 163 },
		{"axis_x": 34 , "axis_y": 15 , "universe": 16 ,"channel": 82 },
		{"axis_x": 34 , "axis_y": 17 , "universe": 16 ,"channel": 1 }
 ```
## Coordonnées triées par universe et channel

```json

{'axis_x': 32, 'axis_y': 17, 'universe': 0, 'channel': 1}
{'axis_x': 32, 'axis_y': 15, 'universe': 0, 'channel': 82}
{'axis_x': 32, 'axis_y': 13, 'universe': 0, 'channel': 163}
{'axis_x': 32, 'axis_y': 11, 'universe': 0, 'channel': 244}
{'axis_x': 32, 'axis_y': 9, 'universe': 0, 'channel': 325}
{'axis_x': 32, 'axis_y': 7, 'universe': 0, 'channel': 406}
{'axis_x': 30, 'axis_y': 7, 'universe': 0, 'channel': 486}
{'axis_x': 30, 'axis_y': 9, 'universe': 1, 'channel': 55}
{'axis_x': 30, 'axis_y': 11, 'universe': 1, 'channel': 136}
{'axis_x': 30, 'axis_y': 13, 'universe': 1, 'channel': 217}
{'axis_x': 30, 'axis_y': 15, 'universe': 1, 'channel': 298}
{'axis_x': 30, 'axis_y': 17, 'universe': 1, 'channel': 379}
{'axis_x': 28, 'axis_y': 17, 'universe': 2, 'channel': 1}
{'axis_x': 28, 'axis_y': 15, 'universe': 2, 'channel': 82}
{'axis_x': 28, 'axis_y': 13, 'universe': 2, 'channel': 163}
{'axis_x': 28, 'axis_y': 11, 'universe': 2, 'channel': 244}
{'axis_x': 28, 'axis_y': 9, 'universe': 2, 'channel': 325}
{'axis_x': 28, 'axis_y': 7, 'universe': 2, 'channel': 382}
{'axis_x': 27, 'axis_y': 18, 'universe': 4, 'channel': 1}
{'axis_x': 29, 'axis_y': 18, 'universe': 4, 'channel': 82}
{'axis_x': 31, 'axis_y': 16, 'universe': 4, 'channel': 163}
{'axis_x': 33, 'axis_y': 18, 'universe': 4, 'channel': 244}
{'axis_x': 33, 'axis_y': 16, 'universe': 4, 'channel': 325}
{'axis_x': 31, 'axis_y': 14, 'universe': 4, 'channel': 406}
{'axis_x': 29, 'axis_y': 16, 'universe': 4, 'channel': 487}
{'axis_x': 27, 'axis_y': 16, 'universe': 5, 'channel': 58}
{'axis_x': 27, 'axis_y': 14, 'universe': 5, 'channel': 139}
{'axis_x': 29, 'axis_y': 14, 'universe': 5, 'channel': 220}
{'axis_x': 31, 'axis_y': 12, 'universe': 5, 'channel': 301}
{'axis_x': 33, 'axis_y': 14, 'universe': 5, 'channel': 382}
{'axis_x': 27, 'axis_y': 12, 'universe': 6, 'channel': 1}
{'axis_x': 29, 'axis_y': 12, 'universe': 6, 'channel': 82}
{'axis_x': 31, 'axis_y': 10, 'universe': 6, 'channel': 163}
{'axis_x': 33, 'axis_y': 12, 'universe': 6, 'channel': 244}
{'axis_x': 33, 'axis_y': 10, 'universe': 6, 'channel': 325}
{'axis_x': 31, 'axis_y': 8, 'universe': 6, 'channel': 406}
{'axis_x': 29, 'axis_y': 10, 'universe': 6, 'channel': 487}
{'axis_x': 27, 'axis_y': 10, 'universe': 7, 'channel': 58}
{'axis_x': 27, 'axis_y': 8, 'universe': 7, 'channel': 139}
{'axis_x': 29, 'axis_y': 8, 'universe': 7, 'channel': 220}
{'axis_x': 31, 'axis_y': 6, 'universe': 7, 'channel': 301}
{'axis_x': 33, 'axis_y': 8, 'universe': 7, 'channel': 382}
{'axis_x': 24, 'axis_y': 17, 'universe': 8, 'channel': 1}
{'axis_x': 24, 'axis_y': 15, 'universe': 8, 'channel': 82}
{'axis_x': 24, 'axis_y': 13, 'universe': 8, 'channel': 163}
{'axis_x': 24, 'axis_y': 11, 'universe': 8, 'channel': 244}
{'axis_x': 24, 'axis_y': 9, 'universe': 8, 'channel': 325}
{'axis_x': 24, 'axis_y': 7, 'universe': 8, 'channel': 406}
{'axis_x': 22, 'axis_y': 7, 'universe': 8, 'channel': 487}
{'axis_x': 22, 'axis_y': 9, 'universe': 9, 'channel': 58}
{'axis_x': 22, 'axis_y': 11, 'universe': 9, 'channel': 139}
{'axis_x': 22, 'axis_y': 13, 'universe': 9, 'channel': 220}
{'axis_x': 22, 'axis_y': 15, 'universe': 9, 'channel': 301}
{'axis_x': 22, 'axis_y': 17, 'universe': 9, 'channel': 382}
{'axis_x': 20, 'axis_y': 17, 'universe': 10, 'channel': 1}
{'axis_x': 20, 'axis_y': 15, 'universe': 10, 'channel': 82}
{'axis_x': 20, 'axis_y': 13, 'universe': 10, 'channel': 163}
{'axis_x': 20, 'axis_y': 11, 'universe': 10, 'channel': 244}
{'axis_x': 20, 'axis_y': 9, 'universe': 10, 'channel': 325}
{'axis_x': 20, 'axis_y': 7, 'universe': 10, 'channel': 406}
{'axis_x': 18, 'axis_y': 7, 'universe': 10, 'channel': 487}
{'axis_x': 18, 'axis_y': 9, 'universe': 11, 'channel': 58}
{'axis_x': 18, 'axis_y': 11, 'universe': 11, 'channel': 139}
{'axis_x': 18, 'axis_y': 13, 'universe': 11, 'channel': 220}
{'axis_x': 18, 'axis_y': 15, 'universe': 11, 'channel': 301}
{'axis_x': 18, 'axis_y': 17, 'universe': 11, 'channel': 382}
{'axis_x': 25, 'axis_y': 18, 'universe': 12, 'channel': 1}
{'axis_x': 23, 'axis_y': 18, 'universe': 12, 'channel': 82}
{'axis_x': 21, 'axis_y': 18, 'universe': 12, 'channel': 163}
{'axis_x': 19, 'axis_y': 18, 'universe': 12, 'channel': 244}
{'axis_x': 19, 'axis_y': 16, 'universe': 12, 'channel': 325}
{'axis_x': 21, 'axis_y': 16, 'universe': 12, 'channel': 406}
{'axis_x': 23, 'axis_y': 16, 'universe': 12, 'channel': 487}
{'axis_x': 25, 'axis_y': 16, 'universe': 13, 'channel': 58}
{'axis_x': 25, 'axis_y': 14, 'universe': 13, 'channel': 139}
{'axis_x': 23, 'axis_y': 14, 'universe': 13, 'channel': 220}
{'axis_x': 19, 'axis_y': 14, 'universe': 13, 'channel': 382}
{'axis_x': 25, 'axis_y': 12, 'universe': 14, 'channel': 1}
{'axis_x': 23, 'axis_y': 12, 'universe': 14, 'channel': 82}
{'axis_x': 21, 'axis_y': 12, 'universe': 14, 'channel': 163}
{'axis_x': 19, 'axis_y': 12, 'universe': 14, 'channel': 244}
{'axis_x': 19, 'axis_y': 10, 'universe': 14, 'channel': 325}
{'axis_x': 21, 'axis_y': 10, 'universe': 14, 'channel': 406}
{'axis_x': 23, 'axis_y': 10, 'universe': 14, 'channel': 487}
{'axis_x': 25, 'axis_y': 10, 'universe': 15, 'channel': 58}
{'axis_x': 25, 'axis_y': 8, 'universe': 15, 'channel': 139}
{'axis_x': 23, 'axis_y': 8, 'universe': 15, 'channel': 220}
{'axis_x': 21, 'axis_y': 8, 'universe': 15, 'channel': 301}
{'axis_x': 19, 'axis_y': 8, 'universe': 15, 'channel': 382}
{'axis_x': 34, 'axis_y': 17, 'universe': 16, 'channel': 1}
{'axis_x': 34, 'axis_y': 15, 'universe': 16, 'channel': 82}
{'axis_x': 34, 'axis_y': 13, 'universe': 16, 'channel': 163}
{'axis_x': 34, 'axis_y': 11, 'universe': 16, 'channel': 244}
{'axis_x': 34, 'axis_y': 9, 'universe': 16, 'channel': 325}
{'axis_x': 34, 'axis_y': 7, 'universe': 16, 'channel': 406}
{'axis_x': 33, 'axis_y': 6, 'universe': 16, 'channel': 487}
{'axis_x': 31, 'axis_y': 18, 'universe': 17, 'channel': 58}
{'axis_x': 29, 'axis_y': 6, 'universe': 17, 'channel': 139}
{'axis_x': 27, 'axis_y': 6, 'universe': 17, 'channel': 220}
{'axis_x': 26, 'axis_y': 17, 'universe': 18, 'channel': 1}
{'axis_x': 26, 'axis_y': 15, 'universe': 18, 'channel': 82}
{'axis_x': 26, 'axis_y': 13, 'universe': 18, 'channel': 163}
{'axis_x': 26, 'axis_y': 11, 'universe': 18, 'channel': 244}
{'axis_x': 26, 'axis_y': 9, 'universe': 18, 'channel': 325}
{'axis_x': 26, 'axis_y': 7, 'universe': 18, 'channel': 406}
{'axis_x': 25, 'axis_y': 6, 'universe': 18, 'channel': 487}
{'axis_x': 23, 'axis_y': 6, 'universe': 19, 'channel': 58}
{'axis_x': 21, 'axis_y': 6, 'universe': 19, 'channel': 139}
{'axis_x': 19, 'axis_y': 6, 'universe': 19, 'channel': 220}
{'axis_x': 25, 'axis_y': 4, 'universe': 20, 'channel': 1}
{'axis_x': 23, 'axis_y': 4, 'universe': 20, 'channel': 82}
{'axis_x': 21, 'axis_y': 4, 'universe': 20, 'channel': 163}
{'axis_x': 20, 'axis_y': 5, 'universe': 20, 'channel': 244}
{'axis_x': 22, 'axis_y': 5, 'universe': 20, 'channel': 325}
{'axis_x': 22, 'axis_y': 3, 'universe': 20, 'channel': 406}
{'axis_x': 23, 'axis_y': 2, 'universe': 20, 'channel': 487}
{'axis_x': 25, 'axis_y': 2, 'universe': 21, 'channel': 58}
{'axis_x': 25, 'axis_y': 0, 'universe': 21, 'channel': 139}
{'axis_x': 24, 'axis_y': 1, 'universe': 21, 'channel': 220}
{'axis_x': 24, 'axis_y': 3, 'universe': 21, 'channel': 301}
{'axis_x': 24, 'axis_y': 5, 'universe': 21, 'channel': 382}
{'axis_x': 25, 'axis_y': 20, 'universe': 22, 'channel': 1}
{'axis_x': 23, 'axis_y': 20, 'universe': 22, 'channel': 82}
{'axis_x': 21, 'axis_y': 20, 'universe': 22, 'channel': 163}
{'axis_x': 20, 'axis_y': 19, 'universe': 22, 'channel': 244}
{'axis_x': 22, 'axis_y': 19, 'universe': 22, 'channel': 325}
{'axis_x': 22, 'axis_y': 21, 'universe': 22, 'channel': 406}
{'axis_x': 23, 'axis_y': 22, 'universe': 22, 'channel': 487}
{'axis_x': 25, 'axis_y': 22, 'universe': 23, 'channel': 58}
{'axis_x': 25, 'axis_y': 24, 'universe': 23, 'channel': 139}
{'axis_x': 24, 'axis_y': 23, 'universe': 23, 'channel': 220}
{'axis_x': 24, 'axis_y': 21, 'universe': 23, 'channel': 301}
{'axis_x': 24, 'axis_y': 19, 'universe': 23, 'channel': 382}
{'axis_x': 14, 'axis_y': 17, 'universe': 24, 'channel': 1}
{'axis_x': 14, 'axis_y': 15, 'universe': 24, 'channel': 82}
{'axis_x': 14, 'axis_y': 13, 'universe': 24, 'channel': 163}
{'axis_x': 14, 'axis_y': 11, 'universe': 24, 'channel': 244}
{'axis_x': 14, 'axis_y': 9, 'universe': 24, 'channel': 325}
{'axis_x': 14, 'axis_y': 7, 'universe': 24, 'channel': 406}
{'axis_x': 12, 'axis_y': 7, 'universe': 24, 'channel': 487}
{'axis_x': 12, 'axis_y': 9, 'universe': 25, 'channel': 58}
{'axis_x': 12, 'axis_y': 11, 'universe': 25, 'channel': 139}
{'axis_x': 12, 'axis_y': 13, 'universe': 25, 'channel': 220}
{'axis_x': 12, 'axis_y': 15, 'universe': 25, 'channel': 301}
{'axis_x': 12, 'axis_y': 17, 'universe': 25, 'channel': 382}
{'axis_x': 10, 'axis_y': 17, 'universe': 26, 'channel': 1}
{'axis_x': 10, 'axis_y': 15, 'universe': 26, 'channel': 82}
{'axis_x': 10, 'axis_y': 13, 'universe': 26, 'channel': 163}
{'axis_x': 10, 'axis_y': 11, 'universe': 26, 'channel': 244}
{'axis_x': 10, 'axis_y': 9, 'universe': 26, 'channel': 325}
{'axis_x': 10, 'axis_y': 7, 'universe': 26, 'channel': 406}
{'axis_x': 9, 'axis_y': 18, 'universe': 28, 'channel': 1}
{'axis_x': 11, 'axis_y': 18, 'universe': 28, 'channel': 82}
{'axis_x': 13, 'axis_y': 16, 'universe': 28, 'channel': 163}
{'axis_x': 15, 'axis_y': 18, 'universe': 28, 'channel': 244}
{'axis_x': 15, 'axis_y': 16, 'universe': 28, 'channel': 325}
{'axis_x': 13, 'axis_y': 14, 'universe': 28, 'channel': 406}
{'axis_x': 11, 'axis_y': 16, 'universe': 28, 'channel': 487}
{'axis_x': 9, 'axis_y': 16, 'universe': 29, 'channel': 58}
{'axis_x': 9, 'axis_y': 14, 'universe': 29, 'channel': 139}
{'axis_x': 11, 'axis_y': 14, 'universe': 29, 'channel': 220}
{'axis_x': 13, 'axis_y': 12, 'universe': 29, 'channel': 301}
{'axis_x': 15, 'axis_y': 14, 'universe': 29, 'channel': 382}
{'axis_x': 9, 'axis_y': 12, 'universe': 30, 'channel': 1}
{'axis_x': 11, 'axis_y': 12, 'universe': 30, 'channel': 82}
{'axis_x': 13, 'axis_y': 10, 'universe': 30, 'channel': 163}
{'axis_x': 15, 'axis_y': 12, 'universe': 30, 'channel': 244}
{'axis_x': 15, 'axis_y': 10, 'universe': 30, 'channel': 325}
{'axis_x': 13, 'axis_y': 8, 'universe': 30, 'channel': 406}
{'axis_x': 11, 'axis_y': 10, 'universe': 30, 'channel': 487}
{'axis_x': 9, 'axis_y': 10, 'universe': 31, 'channel': 58}
{'axis_x': 9, 'axis_y': 8, 'universe': 31, 'channel': 139}
{'axis_x': 11, 'axis_y': 8, 'universe': 31, 'channel': 220}
{'axis_x': 13, 'axis_y': 6, 'universe': 31, 'channel': 301}
{'axis_x': 15, 'axis_y': 8, 'universe': 31, 'channel': 382}
{'axis_x': 6, 'axis_y': 17, 'universe': 32, 'channel': 1}
{'axis_x': 6, 'axis_y': 15, 'universe': 32, 'channel': 82}
{'axis_x': 6, 'axis_y': 13, 'universe': 32, 'channel': 163}
{'axis_x': 6, 'axis_y': 11, 'universe': 32, 'channel': 244}
{'axis_x': 6, 'axis_y': 9, 'universe': 32, 'channel': 325}
{'axis_x': 6, 'axis_y': 7, 'universe': 32, 'channel': 406}
{'axis_x': 4, 'axis_y': 7, 'universe': 32, 'channel': 487}
{'axis_x': 4, 'axis_y': 9, 'universe': 33, 'channel': 58}
{'axis_x': 4, 'axis_y': 11, 'universe': 33, 'channel': 139}
{'axis_x': 4, 'axis_y': 13, 'universe': 33, 'channel': 220}
{'axis_x': 4, 'axis_y': 15, 'universe': 33, 'channel': 301}
{'axis_x': 4, 'axis_y': 17, 'universe': 33, 'channel': 382}
{'axis_x': 2, 'axis_y': 17, 'universe': 34, 'channel': 1}
{'axis_x': 2, 'axis_y': 15, 'universe': 34, 'channel': 82}
{'axis_x': 2, 'axis_y': 13, 'universe': 34, 'channel': 163}
{'axis_x': 2, 'axis_y': 11, 'universe': 34, 'channel': 244}
{'axis_x': 2, 'axis_y': 9, 'universe': 34, 'channel': 325}
{'axis_x': 2, 'axis_y': 7, 'universe': 34, 'channel': 406}
{'axis_x': 0, 'axis_y': 7, 'universe': 34, 'channel': 487}
{'axis_x': 0, 'axis_y': 9, 'universe': 35, 'channel': 58}
{'axis_x': 0, 'axis_y': 11, 'universe': 35, 'channel': 139}
{'axis_x': 0, 'axis_y': 13, 'universe': 35, 'channel': 220}
{'axis_x': 0, 'axis_y': 15, 'universe': 35, 'channel': 301}
{'axis_x': 0, 'axis_y': 17, 'universe': 35, 'channel': 382}
{'axis_x': 7, 'axis_y': 18, 'universe': 36, 'channel': 1}
{'axis_x': 5, 'axis_y': 18, 'universe': 36, 'channel': 82}
{'axis_x': 3, 'axis_y': 18, 'universe': 36, 'channel': 163}
{'axis_x': 1, 'axis_y': 18, 'universe': 36, 'channel': 244}
{'axis_x': 1, 'axis_y': 16, 'universe': 36, 'channel': 325}
{'axis_x': 3, 'axis_y': 16, 'universe': 36, 'channel': 406}
{'axis_x': 5, 'axis_y': 16, 'universe': 36, 'channel': 487}
{'axis_x': 7, 'axis_y': 16, 'universe': 37, 'channel': 58}
{'axis_x': 7, 'axis_y': 14, 'universe': 37, 'channel': 139}
{'axis_x': 5, 'axis_y': 14, 'universe': 37, 'channel': 220}
{'axis_x': 3, 'axis_y': 14, 'universe': 37, 'channel': 301}
{'axis_x': 1, 'axis_y': 14, 'universe': 37, 'channel': 382}
{'axis_x': 7, 'axis_y': 12, 'universe': 38, 'channel': 1}
{'axis_x': 5, 'axis_y': 12, 'universe': 38, 'channel': 82}
{'axis_x': 3, 'axis_y': 12, 'universe': 38, 'channel': 163}
{'axis_x': 1, 'axis_y': 12, 'universe': 38, 'channel': 244}
{'axis_x': 1, 'axis_y': 10, 'universe': 38, 'channel': 325}
{'axis_x': 3, 'axis_y': 10, 'universe': 38, 'channel': 406}
{'axis_x': 5, 'axis_y': 10, 'universe': 38, 'channel': 487}
{'axis_x': 7, 'axis_y': 10, 'universe': 39, 'channel': 58}
{'axis_x': 7, 'axis_y': 8, 'universe': 39, 'channel': 139}
{'axis_x': 5, 'axis_y': 8, 'universe': 39, 'channel': 220}
{'axis_x': 3, 'axis_y': 8, 'universe': 39, 'channel': 301}
{'axis_x': 1, 'axis_y': 8, 'universe': 39, 'channel': 382}
{'axis_x': 16, 'axis_y': 17, 'universe': 40, 'channel': 1}
{'axis_x': 16, 'axis_y': 15, 'universe': 40, 'channel': 82}
{'axis_x': 16, 'axis_y': 13, 'universe': 40, 'channel': 163}
{'axis_x': 16, 'axis_y': 11, 'universe': 40, 'channel': 244}
{'axis_x': 16, 'axis_y': 9, 'universe': 40, 'channel': 325}
{'axis_x': 16, 'axis_y': 7, 'universe': 40, 'channel': 406}
{'axis_x': 15, 'axis_y': 6, 'universe': 40, 'channel': 487}
{'axis_x': 13, 'axis_y': 18, 'universe': 41, 'channel': 58}
{'axis_x': 11, 'axis_y': 6, 'universe': 41, 'channel': 139}
{'axis_x': 9, 'axis_y': 6, 'universe': 41, 'channel': 220}
{'axis_x': 8, 'axis_y': 17, 'universe': 42, 'channel': 1}
{'axis_x': 8, 'axis_y': 15, 'universe': 42, 'channel': 82}
{'axis_x': 8, 'axis_y': 13, 'universe': 42, 'channel': 163}
{'axis_x': 8, 'axis_y': 11, 'universe': 42, 'channel': 244}
{'axis_x': 8, 'axis_y': 9, 'universe': 42, 'channel': 325}
{'axis_x': 8, 'axis_y': 7, 'universe': 42, 'channel': 406}
{'axis_x': 7, 'axis_y': 6, 'universe': 42, 'channel': 487}
{'axis_x': 5, 'axis_y': 6, 'universe': 43, 'channel': 58}
{'axis_x': 3, 'axis_y': 6, 'universe': 43, 'channel': 139}
{'axis_x': 1, 'axis_y': 6, 'universe': 43, 'channel': 220}
{'axis_x': 7, 'axis_y': 4, 'universe': 44, 'channel': 1}
{'axis_x': 5, 'axis_y': 4, 'universe': 44, 'channel': 82}
{'axis_x': 3, 'axis_y': 4, 'universe': 44, 'channel': 163}
{'axis_x': 2, 'axis_y': 5, 'universe': 44, 'channel': 244}
{'axis_x': 4, 'axis_y': 5, 'universe': 44, 'channel': 325}
{'axis_x': 4, 'axis_y': 3, 'universe': 44, 'channel': 406}
{'axis_x': 5, 'axis_y': 2, 'universe': 44, 'channel': 487}
{'axis_x': 7, 'axis_y': 2, 'universe': 45, 'channel': 58}
{'axis_x': 7, 'axis_y': 0, 'universe': 45, 'channel': 139}
{'axis_x': 6, 'axis_y': 1, 'universe': 45, 'channel': 220}
{'axis_x': 6, 'axis_y': 3, 'universe': 45, 'channel': 301}
{'axis_x': 6, 'axis_y': 5, 'universe': 45, 'channel': 382}
{'axis_x': 7, 'axis_y': 20, 'universe': 46, 'channel': 1}
{'axis_x': 5, 'axis_y': 20, 'universe': 46, 'channel': 82}
{'axis_x': 3, 'axis_y': 20, 'universe': 46, 'channel': 163}
{'axis_x': 2, 'axis_y': 19, 'universe': 46, 'channel': 244}
{'axis_x': 4, 'axis_y': 19, 'universe': 46, 'channel': 325}
{'axis_x': 4, 'axis_y': 21, 'universe': 46, 'channel': 406}
{'axis_x': 5, 'axis_y': 22, 'universe': 46, 'channel': 487}
{'axis_x': 7, 'axis_y': 22, 'universe': 47, 'channel': 58}
{'axis_x': 7, 'axis_y': 24, 'universe': 47, 'channel': 139}
{'axis_x': 6, 'axis_y': 23, 'universe': 47, 'channel': 220}
{'axis_x': 6, 'axis_y': 21, 'universe': 47, 'channel': 301}
{'axis_x': 6, 'axis_y': 19, 'universe': 47, 'channel': 382}
{'axis_x': 21, 'axis_y': 14, 'universe': 313, 'channel': 301}

```

## dépliage
Pour la première partie du dépliage on va prendre pour base les bouts de cube suivant. Il vaut voir ensuite pour un autre découpage.
[[img/depliage/base.PNG]]

Dans un premier temps on peut mettre à plat tout les faces du cube et assembler les parties du haut et du bas.
Voici quelque exemple de dépliage à plat avec un assemblage des petites parties
[[img/depliage/plat1.PNG]]
- Avantages:
  - Représentation simple .
  - 
- Désavantages: 
  - Ne montre pas bien les spécificités du cube (haut et bas coupé)

Une deuxième approche peut être de mettre les partie plus en forme de "T"
Voici quelque exemple de dépliage à plat avec un assemblage des petites parties en forme de "T"
[[img/depliage/T.PNG]]
- Avantages
  - Dépliage standard et connu
- Désavantages
  - Ne montre pas bien les spécificités du cube (haut et bas coupé)
  - Trop long par rapport à la largeur

Ensuite on peut voir le cube comme un seul rectangle avec tout les faces collées
[[img/depliage/rectangle.PNG]]
- Avantages
  - Un seul surface
  - Simple à trouvé un systèmes de coordonnées
- Désavantages
  - Ne conserve plus du tout l'aspect de faces et de cube

Il est aussi possible de donner de la perspective en 2D
[[img/depliage/2d_3d.PNG]]
- Avantages
  - Bonne vision 2D_3D du cube
- Désavantages
  - Difficile de représenter à plat
  - Le quadrillage peut être difficilement visible

Une autre vision est la représentation en forme de cercle
[[img/depliage/rond.PNG]]
- Avantages
  - Séparation de partie hautes et basses
  - Cube plus proche de la réalité
- Désavantages
  - Le système de coordonnées peut être coupé si on veut être proche des faces

On peut aussi voir le cube comme si on l'écrasait sur le sol
[[img/depliage/ecrasement.PNG]]
- Avantages
  - On peut s'imaginer le pliage du cube
- Désavantages
  - Il peut y avoir une confusion entre le haut et le bas