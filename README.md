<!--
  Facts here mirror https://me.vinicioslugli.dev/llms-full.txt, which is the source of truth.
  Reconcile against it before editing so the profile and the portfolio never drift apart.
-->

<a href="https://me.vinicioslugli.dev/"><img src="assets/banner.svg" alt="Vinicios Lugli. Software engineer in Araçatuba, Brazil. I build full-stack applications, work with AI, and write low-level systems software."></a>

Building [Lugli2D](https://vinicioslugli.github.io/Lugli2D/), a programming language for 2D games. Below is a whole program beside the game it runs. The car waits at the red light with a single `wait`, and the lit line is the one running.

<img src="assets/lugli.svg" alt="A Lugli2D program beside the game it runs, with the running line lit: a car drives down a road, stops at the crosswalk while the traffic light is red, and drives on when it turns green.">

<details>
<summary>Copy the code</summary>

```lugli
let ROAD: Rect = Rect.from_center((-20.0, 0.0), size: (88.0, 1000.0))
let STOP_LINE: Float = 0.0
let CROSSWALK: Rect = Rect.from_corner((ROAD.min().x + 8.0, STOP_LINE), size: (72.0, 34.0))
let CAR: Vec2 = (36.0, 64.0)
let LIGHT: Vec2 = (ROAD.max().x + 20.0, STOP_LINE - CAR.y)
let LAMP_RADIUS: Float = 8.0

start entity Crossing {
    car: Float = ROAD.min().y
    machine Light {
        initial Go
        state Go { after 1.0s => Caution }
        state Caution { after 0.6s => Stop }
        state Stop { after 1.6s => Go }
    }
    fn ready(self) { self.run(drive) }
    behavior drive {
        while true {
            wait tween(car, to: STOP_LINE - CAR.y, over: 1.0s, ease: Ease.OutCubic)
            wait { self.in_state(Light.Go) } // red means wait
            wait tween(car, to: ROAD.max().y, over: 1.0s, ease: Ease.InCubic)
            car = ROAD.min().y
        }
    }
    fn draw(self) {
        Draw.rect(ROAD, color: Color.hex(0x2B2738))
        for i in 0..5 {
            Draw.rect(CROSSWALK.col(i, of: 5, gap: 8.0), color: Color.WHITE)
        }
        let body = Rect.from_center((ROAD.center().x, car + CAR.y / 2.0), size: CAR)
        Draw.rect(body, color: Color.hex(0xA593FF))
        self.lamp(0, color: Color.hex(0xFF6B6B), on: self.in_state(Light.Stop))
        self.lamp(1, color: Color.hex(0xFFBD75), on: self.in_state(Light.Caution))
        self.lamp(2, color: Color.hex(0x7BD88F), on: self.in_state(Light.Go))
    }
    fn lamp(self, slot: Int, color: Color, on: Bool) {
        let glow = if on { color } else { color.with_alpha(0.2) }
        let spot = LIGHT + (0.0, slot * LAMP_RADIUS * 3.0)
        Draw.circle(spot, radius: LAMP_RADIUS, color: glow)
    }
}
```

</details>

[Projects](https://me.vinicioslugli.dev/#work) · [Experience](https://me.vinicioslugli.dev/#experience) · [About](https://me.vinicioslugli.dev/#about) · [Email](mailto:hi@vinicioslugli.dev) · [LinkedIn](https://www.linkedin.com/in/vinicioslugli/)
