## Basics

* [PWM  remember](https://github.com/greenfox-academy/teaching-materials/tree/master/workshop/hardware/PWM) Atmega examples
* [STM32 board practice](https://github.com/greenfox-academy/teaching-materials/tree/master/project/hardware/stm32-closed-control-loop) STM32 example

## Set up PWM on STM32 board

* [STM32CubeMX Tutorial Series: PWM](http://www.waveshare.com/wiki/STM32CubeMX_Tutorial_Series:_PWM)
* [STM Timers tutorial](https://st-onlinetraining.s3.amazonaws.com/STM32F7-WDG_TIMERS_General_Purpose_Timer/index.html)
* [STM32F7 Online Training](http://www.st.com/content/st_com/en/support/learning/stm32f7-online-training.html) A full range of training courses in both ePresentation and PDF format.
* [Control RC servo with STM32F4](https://stm32f4-discovery.net/2014/10/library-42-control-rc-servo-stm32f4/)
* [stm32f429 eaxamples](https://github.com/MaJerle/stm32f429) A useful Github links with lot of examples.
* [stm32-pwm-servo-sample](https://github.com/wendlers/stm32-pwm-servo-sample)

## Servo settings - TowerPro MG995
* A PWM period of 20ms
* The minimum pulse width is ~675us (corresponds to -90 deg)
* The maximum pulse width is ~2830us (corresponding to +90 deg)
* When the pulse width is outside of this range, control of the servo becomes unresponsive
