# Garden Throw Lab

**A small 3D physics lab:** a robot swings a tennis ball and tries to land it on a target in a garden.

## Play online

**[Open Garden Throw Lab](https://k7aled11.github.io/garden-throw-lab/)** — the game runs directly in your browser.

## Run the project

Start here: [open `index.html`](index.html). Download or clone the repository, then open `index.html` in a modern browser. No build step is needed. An internet connection is required to load Three.js from jsDelivr.

The original project file is also kept as [`Garden Throw Lab2.html`](Garden%20Throw%20Lab2.html).

## How to play

- Adjust the target distance and side offset.
- Set the release angle, gravity, air drag, and ground friction.
- Keep **Auto aim** on to solve for a release speed, or turn it off and choose the speed yourself.
- Select **Throw** or press **Space**. Drag in the 3D view to orbit the camera; use the mouse wheel to zoom.
- Toggle the predicted path, force and velocity arrows, and the robot's live force diagram.
- Try Earth, Moon, and Mars gravity, then compare the predicted landing point and score.

## Physics in the model

The simulation follows a rotating arm, releases the ball tangentially, and integrates its flight with fourth-order Runge–Kutta. Optional quadratic air drag acts during flight. After landing, kinetic friction slows the ball to rest. The side panel reports the release speed, angular speed, centripetal force and acceleration, flight and sliding times, peak height, landing and rest positions, and miss distance.

The model is an educational approximation: it treats the ball as a point mass in a vertical plane, uses a fixed ball mass, and represents air drag and ground friction with simplified coefficients. The garden and robot are visual 3D models; they do not affect the calculated trajectory.

## العربية

**Garden Throw Lab** معمل فيزياء ثلاثي الأبعاد: ذراع روبوت يلفّ ويطلق كرة تنس باتجاه هدف في حديقة.

للتشغيل على جهازك، نزّل المشروع أو اعمل له clone وافتح [`index.html`](index.html) في متصفح حديث. مش محتاج خطوات build، لكن محتاج إنترنت لتحميل مكتبة Three.js. زر **Throw** أو مفتاح **Space** يطلق الكرة. تقدر تغيّر المسافة وزاوية الإطلاق والجاذبية ومقاومة الهواء واحتكاك الأرض، وتشوف المسار والقوى والنتائج.

تقدر [تشغّل اللعبة أونلاين من هنا](https://k7aled11.github.io/garden-throw-lab/)، أو تشغّلها محليًا من `index.html`.

الحسابات نموذج تعليمي مبسّط لحركة الذراع ومقذوف مع مقاومة هواء تربيعية واحتكاك بعد الهبوط؛ تفاصيل الحديقة والروبوت شكلية ولا تدخل في حساب المسار.

## Files

- `index.html` — primary entry point.
- `Garden Throw Lab2.html` — original named project file, kept in sync with the entry point.
