# Autoplay sliders — pause button

WCAG 2.1 SC 2.2.2 requires that any auto-moving content can be paused, stopped, or hidden by the user. All autoplay Swiper sliders must have a pause/play toggle button.

This project uses a centralized `addPauseButtons()` function in `sliders.js` that automatically injects a pause button into every autoplaying `.swiper` element after initialization — unless the element carries the `no-pause` class to opt out.

## Verify `addPauseButtons()` exists and is called

Read `js/sliders.js` and check:

1. The `addPauseButtons()` function is defined. The correct implementation:
   - Iterates over all `.swiper` elements
   - Skips any that have class `no-pause`
   - Checks `swiperInstance.autoplay.running`
   - If true, appends: `<button class="swiper-autoplay-toggle no-button" data-swiper-id="[id]"><i class="fas fa-pause"></i><span class="visually-hidden">Pause</span></button>`

2. `addPauseButtons()` is called at the end of `initializeSliders()`, after all `new Swiper(...)` calls.

3. A delegated click handler on `body` for `.swiper-autoplay-toggle` exists that toggles `swiper.autoplay.stop()` / `swiper.autoplay.start()` and swaps the icon and visually-hidden label between Pause and Play.

**If any part is missing — fix it** by adding the missing piece to `sliders.js`. Reference implementation:

```js
// Add pause/play control to all Swiper instances
function addPauseButtons() {
    $(".swiper").each(function () {
        if ($(this).hasClass("no-pause")) {
            return;
        }
        const swiperID = $(this).attr("id");
        const swiperElement = `#${swiperID}`;
        const swiperInstance = $(swiperElement)[0].swiper;

        if (swiperInstance && swiperInstance.autoplay && swiperInstance.autoplay.running) {
            const $toggleButton = $("<button>")
                .addClass("swiper-autoplay-toggle no-button")
                .attr("data-swiper-id", swiperID)
                .html('<i class="fas fa-pause"></i><span class="visually-hidden">Pause</span>');
            $(this).append($toggleButton);
        }
    });
}

// Event delegation for pause/play buttons
$("body").on("click", ".swiper-autoplay-toggle", function () {
    const swiperID = `#${$(this).attr("data-swiper-id")}`;
    const swiper = $(swiperID)[0].swiper;
    if (swiper.autoplay.running) {
        swiper.autoplay.stop();
        $(this).html('<i class="fas fa-play"></i><span class="visually-hidden">Play</span>');
    } else {
        swiper.autoplay.start();
        $(this).html('<i class="fas fa-pause"></i><span class="visually-hidden">Pause</span>');
    }
});
```

## Identify autoplay sliders

Collect every `new Swiper(...)` call where `autoplay` is set to an object (not `false`). Record its element ID.

```js
// Autoplay — needs pause button coverage
autoplay: {
    delay: autoplayDelay,
    disableOnInteraction: false,
},

// Not autoplay — skip
autoplay: false,
```

## Check each slider's HTML

For each autoplay slider ID, find its corresponding HTML element in the module/template PHP files. Check whether the `.swiper` element carries the `no-pause` class.

**If `no-pause` is absent** — `addPauseButtons()` injects the button at runtime. No further action needed; mark as covered.

**If `no-pause` is present** — the automatic pause button is suppressed. Check the surrounding HTML for a manually placed pause button. A valid manual button must have:

- An `aria-label` attribute OR a `<span class="visually-hidden">` with "Pause" text
- A click handler that calls `swiper.autoplay.stop()` / `swiper.autoplay.start()`

If no manual pause button exists → **flag for review**. Do not auto-add; placement depends on the module's visual layout.

If an autoplay slider ID from `sliders.js` has no matching HTML element anywhere in the project's PHP/template files, flag it as an orphaned definition.

```
Autoplay Slider Report
──────────────────────────────────────────────────
✅  addPauseButtons() — present and called in sliders.js
✅  #slider-testimonials-a — autoplay, covered by addPauseButtons()
✅  #slider-blog-c — autoplay, covered by addPauseButtons()
⚠️  #slider-practices-g — autoplay + no-pause class, no manual pause button found
⚠️  #slider-hero — autoplay, HTML element not found in project files (orphaned)
```
