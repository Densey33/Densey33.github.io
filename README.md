<!DOCTYPE html>
<html lang="hu">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Underwater Fishy Game</title>

  <style>
    * { box-sizing: border-box; }

    body {
      --water-top: #0d3b66;
      --water-mid: #115c8b;
      --water-bottom: #23a6d5;
      --plant-bottom: #2e8b57;
      --plant-dark: #006400;
      --plant-light: #00ff7f;
      --rock-color: #654321;
      margin: 0;
      height: 100vh;
      overflow: hidden;
      background: linear-gradient(to bottom, var(--water-top), var(--water-mid), var(--water-bottom));
      font-family: Arial, sans-serif;
      transition: background .6s ease;
    }

    body.swamp-theme {
      --water-top: #253b2a;
      --water-mid: #405b35;
      --water-bottom: #74804a;
      --plant-bottom: #334d24;
      --plant-dark: #273b1d;
      --plant-light: #91a64a;
      --rock-color: #443b2a;
      background:
        radial-gradient(ellipse at 20% 65%, rgba(173, 160, 78, .20), transparent 27%),
        radial-gradient(ellipse at 75% 55%, rgba(35, 67, 38, .28), transparent 33%),
        linear-gradient(to bottom, var(--water-top), var(--water-mid), var(--water-bottom));
    }

    [hidden] { display: none !important; }

    .plants {
      position: absolute;
      bottom: 0;
      width: 100%;
      height: 50%;
      background: linear-gradient(to top, var(--plant-bottom), transparent);
      overflow: hidden;
      z-index: 0;
      pointer-events: none;
    }

    .plant {
      position: absolute;
      bottom: 0;
      width: 20px;
      background: linear-gradient(to top, var(--plant-dark), var(--plant-light));
      border-radius: 10px;
      opacity: .8;
      animation: sway 3s infinite ease-in-out;
    }

    .swamp-theme .plant {
      width: 13px;
      background: linear-gradient(to top, #283919, #879944);
      border-radius: 50% 50% 4px 4px;
      box-shadow: 9px -18px 0 -4px #657b37, -8px -35px 0 -5px #8c9b4b;
    }

    @keyframes sway {
      0%, 100% { transform: translateX(0) rotate(-2deg); }
      50% { transform: translateX(5px) rotate(3deg); }
    }

    .rocks {
      position: absolute;
      bottom: 0;
      width: 100%;
      height: 20%;
      z-index: 1;
      pointer-events: none;
    }

    .rock {
      position: absolute;
      bottom: 0;
      width: 60px;
      height: 30px;
      background: var(--rock-color);
      border-radius: 50% / 40%;
      opacity: .8;
    }

    .rock:nth-child(1) { left: 15%; width: 80px; height: 40px; }
    .rock:nth-child(2) { left: 50%; width: 60px; height: 25px; }
    .rock:nth-child(3) { left: 75%; width: 100px; height: 50px; }

    .swamp-theme .rocks {
      height: 22%;
      background: linear-gradient(to top, rgba(40, 48, 27, .75), transparent 66%);
    }

    .swamp-theme .rock {
      background:
        radial-gradient(ellipse at 35% 28%, #84754a 0 10%, transparent 12%),
        linear-gradient(145deg, #66583a, #353d29 70%);
      border: 2px solid rgba(37, 45, 26, .8);
      box-shadow: inset 0 6px 8px rgba(186, 170, 99, .18);
    }

    .swamp-theme .rock:nth-child(1) {
      left: 8%; width: 110px; height: 47px;
      border-radius: 60% 35% 18% 15%;
    }

    .swamp-theme .rock:nth-child(2) {
      left: 43%; width: 74px; height: 34px;
      border-radius: 50% 50% 15% 15%;
    }

    .swamp-theme .rock:nth-child(3) {
      left: 78%; width: 125px; height: 55px;
      border-radius: 35% 65% 15% 12%;
    }

    .swamp-theme .rock::after {
      content: "";
      position: absolute;
      width: 45%;
      height: 7px;
      left: 25%;
      top: 24%;
      border-radius: 50%;
      background: rgba(155, 163, 85, .42);
    }

    #bubbles {
      position: absolute;
      inset: 0;
      pointer-events: none;
      z-index: 2;
    }

    .bubble {
      position: absolute;
      bottom: 0;
      border-radius: 50%;
      background: rgba(255, 255, 255, .7);
      opacity: .8;
      animation: rise 10s linear infinite;
    }

    .swamp-theme .bubble {
      background: rgba(191, 199, 121, .58);
      box-shadow: 0 0 5px rgba(202, 194, 104, .3);
    }

    @keyframes rise {
      0% { transform: translateY(0); opacity: .8; }
      100% { transform: translateY(-100vh); opacity: 0; }
    }

    #start-area {
      position: absolute;
      top: 46%;
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 30px;
      padding: 20px;
      transform: translateY(-50%);
      z-index: 999;
    }

    .loader-wrapper { display: flex; align-items: center; }

    .start-menu {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
    }

    .menu-buttons {
      display: flex;
      flex-direction: column;
      gap: 8px;
      width: 100%;
    }

    .menu-buttons button {
      width: 100%;
      min-height: 42px;
      font-size: 16px;
      font-weight: bold;
    }

    #startButton {
      font-size: 2rem;
      padding: 16px 32px;
      border-radius: 8px;
      background: linear-gradient(to bottom, #6366f1, #3b82f6);
      color: white;
      border: none;
      cursor: pointer;
      font-weight: bold;
      box-shadow: 0 6px 20px rgba(59, 130, 246, .45);
    }

    #startButton:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 25px rgba(59, 130, 246, .65);
    }

    .loader {
      display: flex;
      flex-wrap: wrap;
      width: 162px;
      height: 162px;
    }

    .cell {
      width: 52px;
      height: 52px;
      margin: 1px;
      border-radius: 4px;
      animation: ripple 1.2s ease-in-out infinite;
    }

    .d-1 { animation-delay: .1s; }
    .d-2 { animation-delay: .2s; }
    .d-3 { animation-delay: .3s; }
    .d-4 { animation-delay: .4s; }

    .cell:nth-child(1) { --color: #00ff87; }
    .cell:nth-child(2) { --color: #0cfd95; }
    .cell:nth-child(3) { --color: #17fba2; }
    .cell:nth-child(4) { --color: #23f9b2; }
    .cell:nth-child(5) { --color: #30f7c3; }
    .cell:nth-child(6) { --color: #3df5d4; }
    .cell:nth-child(7) { --color: #45f4de; }
    .cell:nth-child(8) { --color: #53f1f0; }
    .cell:nth-child(9) { --color: #60efff; }

    @keyframes ripple {
      0%, 60%, 100% { background-color: transparent; }
      30% { background-color: var(--color); }
    }

    .container {
      background-color: #8f7fb2;
      padding: 14px;
      border-radius: 15px;
      text-align: center;
      box-shadow: 0 6px 18px rgba(0, 0, 0, .25);
    }

    .container h1 {
      color: white;
      margin: 0 0 15px;
      font-size: 20px;
    }

    .buttons {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .choice {
      background-color: #6b3f8f;
      padding: 12px;
      border-radius: 10px;
      cursor: pointer;
      width: 120px;
      font-size: 17px;
      color: white;
      transition: background-color .3s, transform .15s;
      user-select: none;
    }

    .choice.selected,
    .choice:hover { background-color: #9f3fa8; }

    .choice.selected {
      outline: 2px solid #ffe66d;
      transform: scale(1.03);
    }

    button {
      --green: #1BFD9C;
      font-size: 15px;
      padding: .7em 2.7em;
      letter-spacing: .06em;
      position: relative;
      font-family: inherit;
      border-radius: .6em;
      overflow: hidden;
      transition: all .3s;
      line-height: 1.4em;
      border: 2px solid var(--green);
      background: linear-gradient(
        to right,
        rgba(27, 253, 156, .1) 1%,
        transparent 40%,
        transparent 60%,
        rgba(27, 253, 156, .1) 100%
      );
      color: var(--green);
      box-shadow:
        inset 0 0 10px rgba(27, 253, 156, .4),
        0 0 9px 3px rgba(27, 253, 156, .1);
      cursor: pointer;
    }

    button:hover:not(:disabled) {
      color: #82ffc9;
      box-shadow:
        inset 0 0 10px rgba(27, 253, 156, .6),
        0 0 9px 3px rgba(27, 253, 156, .2);
    }

    button:disabled { opacity: .55; cursor: not-allowed; }
    button::before { display: none; }

    .next-button {
      position: fixed;
      right: 28px;
      bottom: 28px;
      z-index: 1002;
      min-width: 150px;
      padding: .9em 2em;
      font-size: 17px;
      background-color: rgba(10, 30, 50, 0.9);
    }

    #skin-screen,
    #level-screen,
    #shop-screen,
    #achievement-screen {
      position: fixed;
      inset: 0;
      z-index: 1000;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      overflow: auto;
      background: rgba(0, 20, 40, .72);
    }

    .skin-card,
    .level-card,
    .shop-card {
      width: min(100%, 1100px);
      max-height: calc(100vh - 32px);
      overflow: auto;
      padding: 24px;
      border: 8px solid #000;
      border-radius: 8px;
      background: rgba(236, 236, 236, .97);
      box-shadow: 0 8px 30px rgba(0, 0, 0, .4);
      text-align: center;
    }

    .skin-card h1,
    .level-card h1,
    .shop-card h1 {
      margin: 0 0 8px;
      color: #111;
    }

    .skin-instructions {
      margin: 0 0 16px;
      color: #333;
      font-size: 14px;
    }

    .character-select-layout {
      display: flex;
      justify-content: center;
      align-items: flex-start;
      gap: 16px;
    }

    .player-select {
      flex: 1 1 0;
      min-width: 0;
      padding: 11px;
      border: 4px solid #111;
      background: #e5e5e5;
    }

    .player-select h2 { margin: 0 0 9px; font-size: 20px; }

    .preview-and-colors {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 10px;
    }

    .character-preview-area {
      width: 160px;
      height: 220px;
      flex: 0 0 160px;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      border: 4px solid #000;
      background:
        radial-gradient(circle at 20% 25%, rgba(255,255,255,.8) 0 5px, transparent 6px),
        radial-gradient(circle at 75% 18%, rgba(255,255,255,.7) 0 8px, transparent 9px),
        linear-gradient(145deg, #a8e6ff, #72d6d0 55%, #b8f7d4);
    }

    .character-preview {
      position: relative;
      width: 110px;
      height: 190px;
      --head-color: #666;
      --body-color: #666;
      --legs-color: #666;
      pointer-events: none;
      filter: drop-shadow(1px 2px 1px rgba(0,0,0,.25));
    }

    .character-preview .head {
      position: absolute;
      width: 37px;
      height: 37px;
      left: 36px;
      top: 8px;
      border: 1px solid rgba(0,0,0,.35);
      border-radius: 50%;
      background: var(--head-color);
      z-index: 5;
    }

    .character-preview .body {
      position: absolute;
      width: 10px;
      height: 90px;
      left: 49px;
      top: 42px;
      border-radius: 5px;
      background: var(--body-color);
      z-index: 3;
    }

    .character-preview .arm-left,
    .character-preview .arm-right {
      position: absolute;
      width: 12px;
      height: 70px;
      border-radius: 6px;
      background: var(--body-color);
      z-index: 5;
    }

    .character-preview .arm-left { left: 25px; top: 38px; transform: rotate(55deg); }
    .character-preview .arm-right { right: 25px; top: 38px; transform: rotate(-55deg); }

    .character-preview .leg-left,
    .character-preview .leg-right {
      position: absolute;
      width: 12px;
      height: 70px;
      border-radius: 6px;
      background: var(--legs-color);
      z-index: 2;
    }

    .character-preview .leg-left { left: 28px; top: 106px; transform: rotate(55deg); }
    .character-preview .leg-right { right: 28px; top: 106px; transform: rotate(-55deg); }

    .wearable { display: none; position: absolute; pointer-events: none; }
    .wearable.visible { display: block; }

    .hat-crown {
      left: 35px;
      top: -3px;
      width: 39px;
      height: 19px;
      border: 2px solid #805300;
      background: linear-gradient(#ffe77a, #d99b00);
      clip-path: polygon(0 100%, 8% 20%, 32% 62%, 50% 0, 69% 62%, 92% 20%, 100% 100%);
      z-index: 8;
    }

    .hat-cap {
      left: 33px;
      top: 5px;
      width: 44px;
      height: 18px;
      border-radius: 16px 16px 4px 4px;
      background: linear-gradient(#ed4545, #a60000);
      border: 2px solid #5d1111;
      z-index: 7;
    }

    .hat-cap::after {
      content: "";
      position: absolute;
      width: 20px;
      height: 6px;
      left: 18px;
      bottom: -5px;
      border-radius: 0 8px 8px 0;
      background: #ba1111;
      border: 1px solid #5d1111;
    }

    .moustache {
      left: 44px;
      top: 27px;
      width: 22px;
      height: 8px;
      z-index: 9;
    }

    .moustache::before,
    .moustache::after {
      content: "";
      position: absolute;
      top: 0;
      width: 12px;
      height: 8px;
      background: #342018;
    }

    .moustache::before { left: 0; transform: rotate(18deg); }
    .moustache::after { right: 0; transform: rotate(-18deg); }

    .hand-prop {
      position: absolute;
      display: none;
      left: 72px;
      top: 69px;
      width: 43px;
      height: 46px;
      z-index: 7;
      pointer-events: none;
    }

    .hand-prop.visible { display: block; }

    .prop-cross,
    .prop-fishing,
    .prop-sword,
    .prop-shield,
    .prop-wand { position: absolute; }

    .prop-cross {
      left: 17px;
      top: 4px;
      width: 8px;
      height: 34px;
      border: 1px solid #704512;
      background: linear-gradient(90deg, #9b671e, #f2cf77, #9b671e);
    }

    .prop-cross::before {
      content: "";
      position: absolute;
      left: -8px;
      top: 8px;
      width: 23px;
      height: 8px;
      background: #d7b557;
      border: 1px solid #704512;
    }

    .prop-fishing {
      left: 18px;
      top: 1px;
      width: 3px;
      height: 43px;
      background: #9b6c32;
      transform: rotate(-18deg);
      transform-origin: bottom;
    }

    .prop-fishing::after {
      content: "";
      position: absolute;
      left: 2px;
      top: -11px;
      width: 1px;
      height: 22px;
      background: #333;
    }

    .prop-sword {
      left: 16px;
      top: -2px;
      width: 11px;
      height: 31px;
      background: linear-gradient(90deg, #8c9dac, #f5fbff 48%, #8799a8);
      border: 1px solid #546675;
      transform: rotate(-28deg);
    }

    .prop-shield {
      left: 9px;
      top: 6px;
      width: 29px;
      height: 35px;
      border: 3px solid #c9a55b;
      border-radius: 8px 8px 13px 13px;
      background: linear-gradient(90deg, #184b79, #70b5cf 50%, #17446c);
    }

    .prop-wand {
      left: 18px;
      top: 3px;
      width: 6px;
      height: 41px;
      border-radius: 4px;
      background: #7545a6;
      transform: rotate(-20deg);
    }

    .prop-wand::before {
      content: "";
      position: absolute;
      left: -4px;
      top: -7px;
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: radial-gradient(circle, #fff6a0, #ffc928 55%, #a84cff);
    }

    .preview-shoes {
      position: absolute;
      inset: 0;
      z-index: 7;
      pointer-events: none;
    }

    .shoe {
      display: none;
      position: absolute;
      width: 22px;
      height: 12px;
      border-radius: 4px 7px 5px 5px;
    }

    .shoe.visible { display: block; }

    .shoe.boot {
      top: 162px;
      background: linear-gradient(90deg, #563514, #b27835 58%, #70451f);
      border: 2px solid #4b2c17;
    }

    .shoe.boot.left { left: 15px; transform: rotate(24deg); }
    .shoe.boot.right { right: 15px; transform: rotate(-24deg); }

    .shoe.cleat {
      top: 166px;
      height: 10px;
      background: linear-gradient(#fafafa, #aaa);
      border: 1px solid #333;
    }

    .shoe.cleat.left { left: 15px; transform: rotate(24deg); }
    .shoe.cleat.right { right: 15px; transform: rotate(-24deg); }

    .color-selectors {
      width: 205px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .color-row {
      display: grid;
      grid-template-columns: 52px 30px 1fr 30px;
      align-items: center;
      gap: 4px;
      min-height: 36px;
      padding-bottom: 4px;
      border-bottom: 2px solid #111;
    }

    .color-label { text-align: left; font-weight: bold; font-size: 12px; }

    .color-arrow,
    .accessory-arrow {
      width: 28px;
      height: 28px;
      padding: 0;
      border: 2px solid #222;
      border-radius: 5px;
      background: #555;
      color: white;
      font-size: 17px;
      line-height: 1;
      box-shadow: none;
    }

    .color-arrow:hover,
    .accessory-arrow:hover {
      background: #333;
      color: white;
      box-shadow: none;
    }

    .color-swatch {
      width: 100%;
      height: 22px;
      border: 3px solid #111;
      background: #666;
    }

    .skin-name {
      margin-top: 7px;
      min-height: 16px;
      color: #222;
      font-size: 11px;
      font-weight: bold;
    }

    .accessory-selectors {
      display: grid;
      gap: 4px;
      margin-top: 7px;
    }

    .accessory-row {
      display: grid;
      grid-template-columns: 48px 26px 1fr 26px;
      align-items: center;
      gap: 3px;
      min-height: 30px;
      padding-top: 3px;
      border-top: 1px solid #777;
    }

    .accessory-label { text-align: left; font-size: 11px; font-weight: bold; }

    .accessory-arrow { width: 25px; height: 25px; font-size: 15px; }

    .accessory-name {
      min-width: 0;
      overflow: hidden;
      color: #222;
      font-size: 10px;
      font-weight: bold;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .control-hint {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 10px;
      margin-top: 9px;
      padding: 7px;
      border-top: 3px solid #111;
      background: #d5d5d5;
      font-weight: bold;
      font-size: 12px;
    }

    .single-player-hint {
      display: none;
      margin-top: 8px;
      padding: 7px;
      border-top: 3px solid #111;
      background: #d5d5d5;
      font-weight: bold;
    }

    #gameCanvas { position: absolute; inset: 0; z-index: 3; }

    #scoreboard,
    #timer,
    #comboNotice,
    #powerupNotice {
      position: absolute;
      left: 10px;
      color: white;
      text-shadow: 1px 1px 3px #000;
      z-index: 10;
      pointer-events: none;
    }

    #scoreboard { top: 10px; font-size: 20px; }
    #timer { top: 40px; font-size: 20px; }
    #comboNotice { top: 68px; font-size: 17px; color: #ffe66d; font-weight: bold; }
    #powerupNotice { top: 94px; font-size: 18px; font-weight: bold; }

    #message {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      color: white;
      font-size: 24px;
      line-height: 1.5;
      background: rgba(0, 0, 0, .85);
      padding: 20px;
      display: none;
      z-index: 20;
      text-align: center;
      border-radius: 12px;
    }

    #extra-icons {
      position: absolute;
      top: 10px;
      right: 10px;
      display: flex;
      align-items: center;
      gap: 8px;
      z-index: 1100;
    }

    .icon-button {
      background: rgba(0, 0, 0, .45);
      border: 1px solid rgba(255,255,255,.7);
      border-radius: 6px;
      cursor: pointer;
      font-size: 1.5rem;
      color: white;
      padding: 5px 8px;
      box-shadow: none;
      letter-spacing: 0;
    }

    .icon-button:hover {
      color: #ffd700;
      background: rgba(0,0,0,.7);
      box-shadow: none;
    }

    #menuButton { font-size: 16px; font-weight: bold; padding: 9px 12px; }

    .level-card { width: min(100%, 1000px); }

    .map-wrap {
      position: relative;
      width: 100%;
      height: min(58vh, 520px);
      min-height: 300px;
      overflow: hidden;
      border: 4px solid #654321;
      border-radius: 10px;
      background:
        radial-gradient(circle at 25% 30%, rgba(160, 128, 72, .35), transparent 45%),
        radial-gradient(circle at 75% 70%, rgba(120, 92, 48, .35), transparent 50%),
        linear-gradient(135deg, #e2d1a8, #c7af7d);
    }

    .map-path {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }

    .level-stop {
      position: absolute;
      transform: translate(-50%, -50%);
      width: 38px;
      height: 38px;
      padding: 0;
      border-radius: 50%;
      color: white;
      font-weight: bold;
      text-shadow: 1px 1px 2px #000;
      background: #147bb0;
      border: 3px solid white;
    }

    .level-stop.locked { filter: grayscale(1); opacity: .58; }
    .level-stop.completed { border-color: #ffe66d; background: #1c8c54; }
    .level-stop.selected { outline: 4px solid #1BFD9C; transform: translate(-50%, -50%) scale(1.12); }

    .level-list,
    .shop-grid,
    .achievement-grid,
    .panel-actions {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 14px;
    }

    .level-list button { padding: 8px 12px; background-color: #16324f; }

    .shop-grid,
    .achievement-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(155px, 1fr));
    }

    .shop-item,
    .achievement-item {
      padding: 12px;
      border: 2px solid #777;
      border-radius: 9px;
      background: #fff;
      transition: transform .2s;
    }

    .achievement-item.unlocked {
      border-color: #d4a017;
      background: linear-gradient(180deg, #fffdf2, #fff5cc);
    }

    .achievement-item.locked {
      opacity: 0.6;
      filter: grayscale(0.8);
    }

    .shop-item .preview,
    .achievement-item .preview { font-size: 32px; margin: 6px; }
    .shop-item button { padding: 8px 12px; background-color: #16324f; }

    #touchControls {
      position: absolute;
      bottom: 12px;
      left: 50%;
      transform: translateX(-50%);
      display: none;
      gap: 18px;
      z-index: 15;
      pointer-events: none;
    }

    .touch-player {
      display: grid;
      grid-template-columns: repeat(3, 38px);
      grid-template-rows: repeat(2, 38px);
      gap: 3px;
      pointer-events: auto;
    }

    .touch-button {
      border: 1px solid rgba(255,255,255,.7);
      border-radius: 8px;
      background: rgba(0,0,0,.4);
      color: white;
      font-size: 17px;
      touch-action: none;
      user-select: none;
      padding: 0;
      box-shadow: none;
    }

    .touch-button.up { grid-column: 2; grid-row: 1; }
    .touch-button.left { grid-column: 1; grid-row: 2; }
    .touch-button.down { grid-column: 2; grid-row: 2; }
    .touch-button.right { grid-column: 3; grid-row: 2; }

    @media (max-width: 800px) {
      #start-area { top: 46%; gap: 15px; flex-wrap: wrap; }
      .loader-wrapper { display: none; }
      .container { max-width: 100%; }
      .start-menu { gap: 8px; }
      .menu-buttons { gap: 6px; }
      .menu-buttons button { min-height: 36px; font-size: 14px; }
      .choice { width: 105px; padding: 11px 6px; font-size: 14px; }
      #startButton { font-size: 1.5rem; padding: 12px 24px; }
      #extra-icons { gap: 4px; }
      .icon-button { font-size: 1.2rem; padding: 5px; }
      #menuButton { font-size: 13px; padding: 8px; }
      #scoreboard, #timer { font-size: 14px; }
      #comboNotice { top: 64px; font-size: 12px; }
      #powerupNotice { top: 82px; font-size: 12px; max-width: 70%; }
      #message { width: calc(100% - 30px); font-size: 20px; }
      #touchControls { display: flex; }
      .touch-player {
        grid-template-columns: repeat(3, 34px);
        grid-template-rows: repeat(2, 34px);
      }
      .touch-button { font-size: 15px; }
      #skin-screen, #level-screen, #shop-screen, #achievement-screen { padding: 7px; }
      .skin-card, .level-card, .shop-card {
        width: 100%;
        max-height: calc(100vh - 14px);
        padding: 11px 7px;
      }
      .skin-card h1, .level-card h1, .shop-card h1 { font-size: 20px; }
      .skin-instructions { font-size: 10px; margin-bottom: 7px; }
      .character-select-layout { gap: 6px; }
      .player-select { padding: 6px 3px; }
      .player-select h2 { font-size: 13px; }
      .preview-and-colors { flex-direction: column; gap: 4px; }
      .character-preview-area {
        width: 112px;
        height: 145px;
        flex-basis: 145px;
      }
      .character-preview { transform: scale(.64); }
      .color-selectors { width: 100%; gap: 4px; }
      .color-row {
        grid-template-columns: 55px 23px 1fr 23px;
        min-height: 27px;
        gap: 2px;
      }
      .color-label { font-size: 9px; }
      .color-arrow { width: 22px; height: 22px; font-size: 14px; }
      .color-swatch { height: 17px; }
      .skin-name { font-size: 8px; margin-top: 3px; }
      .accessory-row {
        grid-template-columns: 34px 21px 1fr 21px;
        min-height: 23px;
        gap: 2px;
      }
      .accessory-label, .accessory-name { font-size: 8px; }
      .accessory-arrow { width: 20px; height: 20px; font-size: 13px; }
      .control-hint { font-size: 9px; margin-top: 5px; padding: 4px; }
      .next-button { right: 9px; bottom: 9px; }
      .map-wrap { min-height: 280px; height: 48vh; }
    }

    @media (max-width: 430px) {
      .character-select-layout { gap: 3px; }
      .player-select { padding: 5px 2px; }
      .player-select h2 { font-size: 11px; }
      .character-preview-area {
        width: 96px;
        height: 125px;
        flex-basis: 125px;
      }
      .character-preview { transform: scale(.54); }
      .accessory-label,
      .accessory-name,
      .color-label,
      .skin-name { font-size: 7px; }
      .level-stop { width: 31px; height: 31px; font-size: 12px; }
    }
  </style>
</head>

<body>
  <div class="plants">
    <div class="plant" style="left:10%;height:150px"></div>
    <div class="plant" style="left:25%;height:100px"></div>
    <div class="plant" style="left:40%;height:180px"></div>
    <div class="plant" style="left:55%;height:130px"></div>
    <div class="plant" style="left:70%;height:160px"></div>
  </div>

  <div class="rocks">
    <div class="rock"></div>
    <div class="rock"></div>
    <div class="rock"></div>
  </div>

  <div id="bubbles"></div>

  <div id="start-area">
    <div class="loader-wrapper">
      <div class="loader">
        <div class="cell d-1"></div><div class="cell d-2"></div><div class="cell d-2"></div>
        <div class="cell d-2"></div><div class="cell d-3"></div><div class="cell d-3"></div>
        <div class="cell d-3"></div><div class="cell d-3"></div><div class="cell d-4"></div>
      </div>
    </div>

    <div class="start-menu">
      <div class="container">
        <h1>SELECT GAME</h1>
        <div class="buttons">
          <div class="choice selected" id="onePlayerChoice">1-PLAYER</div>
          <div class="choice" id="twoPlayerChoice">2-PLAYER</div>
          <div class="choice" id="versusChoice">1v1</div>
        </div>
      </div>

      <div class="menu-buttons">
        <button type="button" id="achievementsButton">Achievements</button>
        <button type="button" id="levelsButton">Pályák</button>
        <button type="button" id="shopButton">Shop</button>
      </div>
    </div>

    <button id="startButton">Start</button>
  </div>

  <section id="skin-screen" hidden>
    <div class="skin-card">
      <h1>Karakterválasztás</h1>
      <p class="skin-instructions">
        A karakter minden testrésze egységes színű. A kiegészítők a Shopban oldhatók fel.
      </p>
      <div class="character-select-layout" id="characterSelectLayout"></div>
    </div>
    <button id="continueButton" class="next-button">Pályaválasztás</button>
  </section>

  <section id="level-screen" hidden>
    <div class="level-card">
      <h1>Pályaválasztás</h1>
      <p id="levelInstruction"></p>
      <div class="map-wrap" id="mapWrap">
        <svg class="map-path" viewBox="0 0 1000 562" preserveAspectRatio="none">
          <polyline
            points="850,450 760,380 680,430 600,315 520,350 430,250 350,300 270,185 175,220 90,90"
            fill="none"
            stroke="#8c251d"
            stroke-width="10"
            stroke-dasharray="18 14"/>
        </svg>
        <div id="levelStops"></div>
      </div>
      <div class="level-list" id="levelList"></div>
      <div class="panel-actions">
        <button id="levelsBackButton" style="background-color:#16324f;">Vissza</button>
        <button id="playLevelButton" style="background-color:#16324f;">Játék indítása</button>
      </div>
    </div>
  </section>

  <section id="shop-screen" hidden>
    <div class="shop-card">
      <h1>Shop</h1>
      <p>Arany: <strong id="shopGold">0</strong> 🪙</p>
      <p>Az új pályák első teljesítésével aranyat kapsz.</p>
      <div class="shop-grid" id="shopGrid"></div>
      <div class="panel-actions"><button id="shopBackButton" style="background-color:#16324f;">Vissza</button></div>
    </div>
  </section>

  <section id="achievement-screen" hidden>
    <div class="shop-card">
      <h1>Achievements</h1>
      <p>Teljesített pályák: <strong id="achievementCount">0</strong> / 10 | Összes fogott hal: <strong id="totalFishCount">0</strong></p>
      <div class="achievement-grid" id="achievementGrid"></div>
      <div class="panel-actions"><button id="achievementBackButton" style="background-color:#16324f;">Vissza</button></div>
    </div>
  </section>

  <canvas id="gameCanvas"></canvas>

  <div id="extra-icons">
    <button id="musicToggle" class="icon-button" title="Hang/Zene be/ki">🎵</button>
    <button id="pauseResume" class="icon-button" title="Szünet/Folytatás">⏸️</button>
    <button id="resetGame" class="icon-button" title="Újrakezdés">🔄</button>
    <button id="menuButton" class="icon-button" title="Vissza a menübe">Menu</button>
  </div>

  <div id="scoreboard">Pontszám: 0 | Célpont: 40</div>
  <div id="timer">Idő: 0:00:000</div>
  <div id="comboNotice"></div>
  <div id="powerupNotice"></div>
  <div id="message"></div>

  <div id="touchControls">
    <div class="touch-player">
      <button class="touch-button up" data-player="0" data-key="w">▲</button>
      <button class="touch-button left" data-player="0" data-key="a">◀</button>
      <button class="touch-button down" data-player="0" data-key="s">▼</button>
      <button class="touch-button right" data-player="0" data-key="d">▶</button>
    </div>
    <div class="touch-player">
      <button class="touch-button up" data-player="1" data-key="ArrowUp">▲</button>
      <button class="touch-button left" data-player="1" data-key="ArrowLeft">◀</button>
      <button class="touch-button down" data-player="1" data-key="ArrowDown">▼</button>
      <button class="touch-button right" data-player="1" data-key="ArrowRight">▶</button>
    </div>
  </div>

  <audio id="backgroundMusic" src="denes2(all credit mine).mp3" loop></audio>

  <script>
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");

    let width = window.innerWidth;
    let height = window.innerHeight;
    let gameMode = "single";

    // Pályák változatosabb akadályokkal
    const levels = [
      { name: "1. Vizes pálya", target: 40, reward: 0, type: "normal" },
      { name: "2. Bombás pálya", target: 45, reward: 20, type: "bombs" },
      { name: "3. Medúzás, időre", target: 50, reward: 25, type: "jellyfish", timeLimit: 60 },
      { name: "4. Korallzátony", target: 50, reward: 15, type: "normal" },
      { name: "5. Mocsaras láp", target: 55, reward: 20, type: "swamp" },
      { name: "6. Mélytengeri aknamező", target: 55, reward: 20, type: "bombs" },
      { name: "7. Medúzaraj", target: 60, reward: 25, type: "jellyfish", timeLimit: 65 },
      { name: "8. Ködös mocsár", target: 60, reward: 25, type: "swamp_bombs" },
      { name: "9. Viharos öböl", target: 65, reward: 30, type: "mixed" },
      { name: "10. Nagy óceán", target: 75, reward: 40, type: "mixed", timeLimit: 75 }
    ];

    let selectedLevel = 0;
    let currentLevel = 0;
    const unlockedLevels = new Set([0]);
    const completedLevels = new Set();
    let gold = 0;
    let totalCaughtFish = 0;

    const accessoryShop = [
      { name: "Korona", id: "crown", slot: "head", price: 20, emoji: "👑" },
      { name: "Baseballsapka", id: "cap", slot: "head", price: 15, emoji: "🧢" },
      { name: "Bajusz", id: "moustache", slot: "head", price: 12, emoji: "🥸" },
      { name: "Kereszt", id: "cross", slot: "hand", price: 18, emoji: "✝️" },
      { name: "Horgászbot", id: "fishing", slot: "hand", price: 16, emoji: "🎣" },
      { name: "Kard", id: "sword", slot: "hand", price: 22, emoji: "⚔️" },
      { name: "Pajzs", id: "shield", slot: "hand", price: 20, emoji: "🛡️" },
      { name: "Varázspálca", id: "wand", slot: "hand", price: 25, emoji: "🪄" },
      { name: "Gumicsizma", id: "boots", slot: "legs", price: 15, emoji: "🥾" },
      { name: "Stoplis cipő", id: "cleats", slot: "legs", price: 18, emoji: "👟" }
    ];

    const ownedAccessories = new Set();

    const colorOptions = [
      { name: "Grafit", color: "#666666" },
      { name: "Óceánkék", color: "#168aad" },
      { name: "Korallpiros", color: "#e63946" },
      { name: "Napsárga", color: "#e9a800" },
      { name: "Lila", color: "#7b2cbf" },
      { name: "Smaragdzöld", color: "#16803c" },
      { name: "Fehér", color: "#f5f5f5" },
      { name: "Rózsaszín", color: "#ff4fa3" },
      { name: "Türkiz", color: "#00b8a9" },
      { name: "Narancs", color: "#ff7b00" },
      { name: "Sötétkék", color: "#153e90" },
      { name: "Mentazöld", color: "#65d6ad" },
      { name: "Bordó", color: "#800f2f" },
      { name: "Arany", color: "#d4a017" }
    ];

    const accessoryOptions = {
      head: [
        { name: "Nincs", id: null },
        { name: "Korona", id: "crown" },
        { name: "Baseballsapka", id: "cap" },
        { name: "Bajusz", id: "moustache" }
      ],
      hand: [
        { name: "Nincs", id: null },
        { name: "Kereszt", id: "cross" },
        { name: "Horgászbot", id: "fishing" },
        { name: "Kard", id: "sword" },
        { name: "Pajzs", id: "shield" },
        { name: "Varázspálca", id: "wand" }
      ],
      legs: [
        { name: "Nincs", id: null },
        { name: "Gumicsizma", id: "boots" },
        { name: "Stoplis cipő", id: "cleats" }
      ]
    };

    const slotNames = { head: "Fej", hand: "Kéz", legs: "Láb" };
    const playerColorIndexes = [0, 2];
    const playerAccessoryIndexes = [
      { head: 0, hand: 0, legs: 0 },
      { head: 0, hand: 0, legs: 0 }
    ];

    const players = [
      {
        x: 0, y: 0, size: 50, baseSpeed: 5, keys: {},
        sizeMultiplier: 1, color: "#666666",
        accessories: { head: null, hand: null, legs: null }
      },
      {
        x: 0, y: 0, size: 50, baseSpeed: 5, keys: {},
        sizeMultiplier: 1, color: "#e63946",
        accessories: { head: null, hand: null, legs: null }
      }
    ];

    const fishes = [];
    const rareFishes = [];
    const powerUps = [];
    const bombs = [];
    const jellyfish = [];
    const particles = [];
    const floatingTexts = [];
    const maxPowerUps = 5;
    const isMobile = () => window.matchMedia("(max-width: 800px)").matches;

    let score = 0;
    let playerScores = [0, 0];
    let gameStarted = false;
    let paused = false;
    let pauseStartedAt = 0;
    let gameOver = false;
    let animationFrameId = null;
    let startTime = 0;
    let elapsedTimeMs = 0;
    let timerId = null;

    let lives = 3;
    let levelElapsedMs = 0;
    let levelStartedAt = 0;
    const bombCooldown = [0, 0];
    const jellyCooldown = [0, 0];

    // Kombó rendszer
    const comboCount = [0, 0];
    const lastCatchAt = [0, 0];

    let freezeUntil = [0, 0];
    let slowUntil = [0, 0];
    let speedUntil = [0, 0];
    let controlsReversedUntil = [0, 0];
    let shieldUntil = [0, 0];
    let magnetUntil = [0, 0];
    let fishFreezeUntil = 0;
    let fishSlowUntil = 0;

    let powerUpSpawnTimeout = null;
    let powerUpNoticeTimeout = null;
    let goldenFishTimeout = null;
    let goldenFish = null;
    const sizeEffectTimeouts = [null, null];

    const music = document.getElementById("backgroundMusic");
    let musicEnabled = true;

    // Beépített Web Audio API hangeffektek (külső fájl nélkül is működik)
    let audioCtx = null;
    function playSound(type) {
      if (!musicEnabled) return;
      try {
        if (!audioCtx) {
          audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtx.state === "suspended") audioCtx.resume();

        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        const now = audioCtx.currentTime;

        if (type === "catch") {
          osc.type = "sine";
          osc.frequency.setValueAtTime(520, now);
          osc.frequency.exponentialRampToValueAtTime(880, now + 0.12);
          gain.gain.setValueAtTime(0.12, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
          osc.start(now);
          osc.stop(now + 0.12);
        } else if (type === "rare") {
          osc.type = "triangle";
          osc.frequency.setValueAtTime(660, now);
          osc.frequency.setValueAtTime(990, now + 0.08);
          osc.frequency.setValueAtTime(1320, now + 0.16);
          gain.gain.setValueAtTime(0.15, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
          osc.start(now);
          osc.stop(now + 0.25);
        } else if (type === "powerup") {
          osc.type = "sine";
          osc.frequency.setValueAtTime(400, now);
          osc.frequency.exponentialRampToValueAtTime(1200, now + 0.22);
          gain.gain.setValueAtTime(0.14, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.22);
          osc.start(now);
          osc.stop(now + 0.22);
        } else if (type === "bomb") {
          osc.type = "sawtooth";
          osc.frequency.setValueAtTime(140, now);
          osc.frequency.exponentialRampToValueAtTime(40, now + 0.35);
          gain.gain.setValueAtTime(0.22, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
          osc.start(now);
          osc.stop(now + 0.35);
        } else if (type === "win") {
          osc.type = "triangle";
          [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
            osc.frequency.setValueAtTime(freq, now + i * 0.1);
          });
          gain.gain.setValueAtTime(0.16, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.45);
          osc.start(now);
          osc.stop(now + 0.45);
        }
      } catch (_) {}
    }

    function spawnParticles(x, y, color, count = 10) {
      for (let i = 0; i < count; i++) {
        const angle = Math.random() * Math.PI * 2;
        const speed = 1.5 + Math.random() * 3.5;
        particles.push({
          x,
          y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          radius: 2 + Math.random() * 3.5,
          color,
          life: 1
        });
      }
    }

    function spawnFloatingText(x, y, text, color = "#ffffff") {
      floatingTexts.push({
        x,
        y,
        text,
        color,
        life: 1
      });
    }

    function updateAndDrawEffects() {
      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.x += p.vx;
        p.y += p.vy;
        p.life -= 0.035;
        if (p.life <= 0) {
          particles.splice(i, 1);
          continue;
        }
        ctx.save();
        ctx.globalAlpha = p.life;
        ctx.fillStyle = p.color;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      for (let i = floatingTexts.length - 1; i >= 0; i--) {
        const ft = floatingTexts[i];
        ft.y -= 1.2;
        ft.life -= 0.025;
        if (ft.life <= 0) {
          floatingTexts.splice(i, 1);
          continue;
        }
        ctx.save();
        ctx.globalAlpha = ft.life;
        ctx.font = "bold 18px Arial, sans-serif";
        ctx.textAlign = "center";
        ctx.fillStyle = "#000";
        ctx.fillText(ft.text, ft.x + 1, ft.y + 1);
        ctx.fillStyle = ft.color;
        ctx.fillText(ft.text, ft.x, ft.y);
        ctx.restore();
      }
    }

    function characterMarkup(index) {
      return `
        <div class="player-select" id="player-select-${index}" ${index === 1 ? "hidden" : ""}>
          <h2>${index + 1}. JÁTÉKOS</h2>
          <div class="preview-and-colors">
            <div class="character-preview-area">
              <div class="character-preview" id="preview-character-${index}">
                <div class="wearable hat-crown" data-headwear="crown"></div>
                <div class="wearable hat-cap" data-headwear="cap"></div>
                <div class="wearable moustache" data-headwear="moustache"></div>
                <div class="hand-prop" data-hand-prop="cross"><div class="prop-cross"></div></div>
                <div class="hand-prop" data-hand-prop="fishing"><div class="prop-fishing"></div></div>
                <div class="hand-prop" data-hand-prop="sword"><div class="prop-sword"></div></div>
                <div class="hand-prop" data-hand-prop="shield"><div class="prop-shield"></div></div>
                <div class="hand-prop" data-hand-prop="wand"><div class="prop-wand"></div></div>
                <div class="preview-shoes">
                  <div class="shoe boot left" data-shoe="boots"></div>
                  <div class="shoe boot right" data-shoe="boots"></div>
                  <div class="shoe cleat left" data-shoe="cleats"></div>
                  <div class="shoe cleat right" data-shoe="cleats"></div>
                </div>
                <div class="head"></div>
                <div class="body"></div>
                <div class="arm-left"></div>
                <div class="arm-right"></div>
                <div class="leg-left"></div>
                <div class="leg-right"></div>
              </div>
            </div>
            <div class="color-selectors">
              <div class="color-row">
                <span class="color-label">Karakter színe</span>
                <button class="color-arrow" data-player="${index}" data-step="-1">←</button>
                <span class="color-swatch" id="swatch-${index}"></span>
                <button class="color-arrow" data-player="${index}" data-step="1">→</button>
              </div>
            </div>
          </div>
          <div class="skin-name" id="skin-name-${index}"></div>
          <div class="accessory-selectors" data-accessory-player="${index}"></div>
          <div class="single-player-hint" id="single-player-hint">Irányítás: WASD</div>
          <div class="control-hint multiplayer-hint">
            ${index === 0 ? "WASD irányítja az 1. játékost" : "A nyilak irányítják a 2. játékost"}
          </div>
        </div>`;
    }

    document.getElementById("characterSelectLayout").innerHTML =
      characterMarkup(0) + characterMarkup(1);

    function getPlayerScale() {
      return isMobile() ? .62 : 1;
    }

    function getPlayerSize(player) {
      return player.size * player.sizeMultiplier * getPlayerScale();
    }

    function hasBombs(levelType) {
      return ["bombs", "swamp_bombs", "mixed"].includes(levelType);
    }

    function hasJellyfish(levelType) {
      return ["jellyfish", "mixed"].includes(levelType);
    }

    function resizeCanvas() {
      width = window.innerWidth;
      height = window.innerHeight;
      const ratio = window.devicePixelRatio || 1;

      canvas.width = width * ratio;
      canvas.height = height * ratio;
      canvas.style.width = width + "px";
      canvas.style.height = height + "px";
      ctx.setTransform(ratio, 0, 0, ratio, 0, 0);

      players[0].x = Math.min(players[0].x || width / 3, width - 25);
      players[0].y = Math.min(players[0].y || height / 2, height - 25);
      players[1].x = Math.min(players[1].x || (2 * width) / 3, width - 25);
      players[1].y = Math.min(players[1].y || height / 2, height - 25);

      if (gameStarted) {
        const type = levels[currentLevel].type;
        if (hasBombs(type) && bombs.length === 0) {
          for (let i = 0; i < 10; i++) bombs.push(createBomb());
        }
        if (hasJellyfish(type) && jellyfish.length === 0) {
          for (let i = 0; i < 7; i++) jellyfish.push(createJellyfish(i));
        }
      }
    }

    function showPowerUpNotice(text) {
      const notice = document.getElementById("powerupNotice");
      notice.textContent = text;
      clearTimeout(powerUpNoticeTimeout);
      powerUpNoticeTimeout = setTimeout(() => notice.textContent = "", 2500);
    }

    // Kék hal továbbfejlesztve: úszás irányába fordul, szeme és mozgó uszonya van
    function createBlueFish() {
      const dir = ["left", "right", "up", "down"][Math.floor(Math.random() * 4)];
      return {
        size: 40,
        x: Math.random() * Math.max(1, width - 40),
        y: Math.random() * Math.max(1, height - 40),
        baseSpeed: 1.2 + Math.random() * 2,
        direction: dir,
        swimPhase: Math.random() * Math.PI * 2,

        move() {
          if (performance.now() < fishFreezeUntil) return;
          const speed = this.baseSpeed * (performance.now() < fishSlowUntil ? .6 : 1);
          this.swimPhase += 0.15;

          if (this.direction === "left") this.x -= speed;
          if (this.direction === "right") this.x += speed;
          if (this.direction === "up") this.y -= speed;
          if (this.direction === "down") this.y += speed;

          if (this.x < -this.size) this.x = width + this.size;
          if (this.x > width + this.size) this.x = -this.size;
          if (this.y < -this.size) this.y = height + this.size;
          if (this.y > height + this.size) this.y = -this.size;
        },

        draw() {
          ctx.save();
          ctx.translate(this.x, this.y);

          if (this.direction === "left") ctx.scale(-1, 1);
          else if (this.direction === "up") ctx.rotate(-Math.PI / 2);
          else if (this.direction === "down") ctx.rotate(Math.PI / 2);

          const tailWag = Math.sin(this.swimPhase) * 3;

          // Farokúszó (bal oldalon, mert alapból jobbra néz)
          ctx.fillStyle = "#0066cc";
          ctx.beginPath();
          ctx.moveTo(-this.size * 0.45, 0);
          ctx.lineTo(-this.size * 0.72, -6 + tailWag);
          ctx.lineTo(-this.size * 0.72, 6 + tailWag);
          ctx.closePath();
          ctx.fill();

          // Test
          ctx.fillStyle = "#0099ff";
          ctx.beginPath();
          ctx.ellipse(0, 0, this.size / 2, this.size / 4, 0, 0, Math.PI * 2);
          ctx.fill();

          // Szem
          ctx.fillStyle = "#fff";
          ctx.beginPath();
          ctx.arc(this.size * 0.25, -3, 3, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "#111";
          ctx.beginPath();
          ctx.arc(this.size * 0.27, -3, 1.5, 0, Math.PI * 2);
          ctx.fill();

          ctx.restore();
        }
      };
    }

    function createRareFish() {
      return {
        x: Math.random() * Math.max(1, width - 40),
        y: Math.random() * Math.max(1, height - 40),
        size: 40,
        visible: true,
        directionX: Math.random() < .5 ? -1 : 1,
        directionY: Math.random() < .5 ? -1 : 1,

        move() {
          if (!this.visible || performance.now() < fishFreezeUntil) return;

          const speed = 1.6 * (performance.now() < fishSlowUntil ? .6 : 1);
          this.x += this.directionX * speed;
          this.y += this.directionY * speed;

          if (this.x < this.size / 2 || this.x > width - this.size / 2) {
            this.directionX *= -1;
          }
          if (this.y < this.size / 2 || this.y > height - this.size / 2) {
            this.directionY *= -1;
          }

          this.x = Math.max(this.size / 2, Math.min(width - this.size / 2, this.x));
          this.y = Math.max(this.size / 2, Math.min(height - this.size / 2, this.y));
        },

        draw() {
          if (!this.visible) return;

          const direction = this.directionX < 0 ? -1 : 1;

          ctx.save();
          ctx.translate(this.x, this.y);
          ctx.scale(direction, 1);

          ctx.fillStyle = "#f0a500";
          ctx.beginPath();
          ctx.moveTo(-this.size * .30, 0);
          ctx.lineTo(-this.size * .58, -this.size * .23);
          ctx.lineTo(-this.size * .58, this.size * .23);
          ctx.closePath();
          ctx.fill();

          ctx.fillStyle = "#e69500";
          ctx.beginPath();
          ctx.moveTo(-this.size * .18, -this.size * .16);
          ctx.lineTo(0, -this.size * .43);
          ctx.lineTo(this.size * .18, -this.size * .16);
          ctx.closePath();
          ctx.fill();

          ctx.fillStyle = "#ffd700";
          ctx.beginPath();
          ctx.ellipse(0, 0, this.size * .42, this.size * .28, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "#f0a500";
          ctx.beginPath();
          ctx.moveTo(-this.size * .12, this.size * .20);
          ctx.lineTo(0, this.size * .38);
          ctx.lineTo(this.size * .13, this.size * .20);
          ctx.closePath();
          ctx.fill();

          ctx.fillStyle = "#f4a900";
          ctx.beginPath();
          ctx.arc(-this.size * .12, -this.size * .04, 3, 0, Math.PI * 2);
          ctx.arc(this.size * .06, this.size * .07, 3, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "#111";
          ctx.beginPath();
          ctx.arc(this.size * .25, -this.size * .08, 3.5, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "#fff";
          ctx.beginPath();
          ctx.arc(this.size * .27, -this.size * .10, 1.3, 0, Math.PI * 2);
          ctx.fill();

          ctx.restore();
        }
      };
    }

    function createGoldenFish() {
      const angle = Math.random() * Math.PI * 2;
      const speed = 4 + Math.random() * 2;

      return {
        x: Math.random() * width,
        y: 100 + Math.random() * Math.max(1, height - 200),
        size: 34,
        visible: true,
        expiresAt: performance.now() + 9000,
        velocityX: Math.cos(angle) * speed,
        velocityY: Math.sin(angle) * speed,

        move() {
          if (!this.visible) return;

          this.x += this.velocityX;
          this.y += this.velocityY;

          if (
            this.x < -this.size || this.x > width + this.size ||
            this.y < -this.size || this.y > height + this.size ||
            performance.now() >= this.expiresAt
          ) {
            this.visible = false;
          }
        },

        draw() {
          if (!this.visible) return;

          ctx.save();
          ctx.translate(this.x, this.y);
          if (this.velocityX < 0) ctx.scale(-1, 1);

          ctx.shadowColor = "#ffd700";
          ctx.shadowBlur = 18;
          ctx.fillStyle = "#ffd700";

          ctx.beginPath();
          ctx.ellipse(0, 0, this.size / 2, this.size / 3, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.beginPath();
          ctx.moveTo(-this.size / 2, 0);
          ctx.lineTo(-this.size / 2 - 12, -8);
          ctx.lineTo(-this.size / 2 - 12, 8);
          ctx.closePath();
          ctx.fill();

          ctx.restore();
        }
      };
    }

    function createBomb() {
      const margin = 60;
      let bx, by;
      // Ne spawnoljon közvetlenül a játékosokra
      do {
        bx = margin + Math.random() * Math.max(1, width - margin * 2);
        by = 110 + Math.random() * Math.max(1, height - 210);
      } while (
        Math.hypot(bx - players[0].x, by - players[0].y) < 110 ||
        (gameMode !== "single" && Math.hypot(bx - players[1].x, by - players[1].y) < 110)
      );

      return { x: bx, y: by, radius: 19 };
    }

    function createJellyfish(index) {
      return {
        x: 60 + Math.random() * Math.max(1, width - 120),
        y: 110 + Math.random() * Math.max(1, height - 210),
        radius: 22,
        phase: Math.random() * Math.PI * 2,
        index
      };
    }

    function setupLevelHazards() {
      bombs.length = 0;
      jellyfish.length = 0;
      lives = 3;
      levelElapsedMs = 0;
      levelStartedAt = performance.now();
      bombCooldown[0] = bombCooldown[1] = 0;
      jellyCooldown[0] = jellyCooldown[1] = 0;
      comboCount[0] = comboCount[1] = 0;
      lastCatchAt[0] = lastCatchAt[1] = 0;

      const type = levels[currentLevel].type;
      if (hasBombs(type)) {
        const count = type === "mixed" ? 7 : 11;
        for (let i = 0; i < count; i++) bombs.push(createBomb());
      }

      if (hasJellyfish(type)) {
        const count = type === "mixed" ? 5 : 8;
        for (let i = 0; i < count; i++) jellyfish.push(createJellyfish(i));
      }
    }

    function resetRareFishes() {
      rareFishes.length = 0;
      for (let i = 0; i < 12; i++) rareFishes.push(createRareFish());
    }

    for (let i = 0; i < 12; i++) fishes.push(createBlueFish());

    function updateTimerDisplay() {
      const totalMs = Math.floor(elapsedTimeMs);
      const minutes = Math.floor(totalMs / 60000);
      const seconds = Math.floor((totalMs % 60000) / 1000);
      const milliseconds = totalMs % 1000;

      let text =
        `Idő: ${minutes}:${String(seconds).padStart(2, "0")}:${String(milliseconds).padStart(3, "0")}`;

      if (gameStarted && levels[currentLevel].timeLimit) {
        const remaining = Math.max(
          0,
          levels[currentLevel].timeLimit * 1000 - levelElapsedMs
        );
        text += ` | Pályaidő: 0:${String(Math.ceil(remaining / 1000)).padStart(2, "0")}`;
      }

      document.getElementById("timer").textContent = text;
    }

    function startTimer() {
      stopTimer();
      startTime = performance.now() - elapsedTimeMs;

      timerId = setInterval(() => {
        if (!paused && gameStarted && !gameOver) {
          const now = performance.now();
          elapsedTimeMs = now - startTime;

          if (levels[currentLevel].timeLimit) {
            levelElapsedMs = now - levelStartedAt;
          }

          updateTimerDisplay();
          checkLevelTimeout();
        }
      }, 30);
    }

    function stopTimer() {
      if (timerId !== null) {
        clearInterval(timerId);
        timerId = null;
      }
    }

    function resetTimer() {
      stopTimer();
      elapsedTimeMs = 0;
      startTime = 0;
      updateTimerDisplay();
    }

    function updateScoreboard() {
      const scoreboard = document.getElementById("scoreboard");

      if (gameMode === "versus") {
        scoreboard.textContent =
          `Pálya ${currentLevel + 1}/10 | 1. játékos: ${playerScores[0]}/35 | 2. játékos: ${playerScores[1]}/35`;
      } else {
        scoreboard.textContent =
          `Pálya ${currentLevel + 1}/10 | Pontszám: ${score}/${levels[currentLevel].target} | Élet: ${"❤️".repeat(lives)}${"🖤".repeat(3 - lives)}`;
      }
    }

    function showMessage(text) {
      const el = document.getElementById("message");
      el.innerHTML = text;
      el.style.display = text ? "block" : "none";
    }

    function getActivePlayers() {
      return gameMode === "single" ? [players[0]] : players;
    }

    function isShielded(index) {
      return performance.now() < shieldUntil[index];
    }

    function movePlayers() {
      if (!gameStarted || paused || gameOver) return;

      const now = performance.now();

      for (const player of getActivePlayers()) {
        const index = player === players[0] ? 0 : 1;
        if (now < freezeUntil[index]) continue;

        const speed = player.baseSpeed *
          (now < slowUntil[index] ? .5 : 1) *
          (now < speedUntil[index] ? 1.4 : 1);

        let up = index === 0 ? player.keys.w : player.keys.ArrowUp;
        let down = index === 0 ? player.keys.s : player.keys.ArrowDown;
        let left = index === 0 ? player.keys.a : player.keys.ArrowLeft;
        let right = index === 0 ? player.keys.d : player.keys.ArrowRight;

        if (gameMode === "versus" && now < controlsReversedUntil[index]) {
          [up, down] = [down, up];
          [left, right] = [right, left];
        }

        if (up) player.y -= speed;
        if (down) player.y += speed;
        if (left) player.x -= speed;
        if (right) player.x += speed;

        const size = getPlayerSize(player);
        player.x = Math.max(size / 2, Math.min(width - size / 2, player.x));
        player.y = Math.max(size / 2, Math.min(height - size / 2, player.y));
      }
    }

    function drawPlayer(player, index) {
      const scale = player.sizeMultiplier * getPlayerScale();
      const size = player.size * scale;
      const x = player.x;
      const headY = player.y - size / 4;
      const torsoTop = headY + 10 * scale;
      const torsoBottom = player.y + size / 4;
      const footY = player.y + size / 2;

      ctx.save();

      if (isShielded(index)) {
        ctx.strokeStyle = "#6ff";
        ctx.lineWidth = 4 * getPlayerScale();
        ctx.shadowColor = "#6ff";
        ctx.shadowBlur = 15;
        ctx.beginPath();
        ctx.arc(x, player.y, size * .8, 0, Math.PI * 2);
        ctx.stroke();
        ctx.shadowBlur = 0;
      }

      ctx.strokeStyle = player.color;
      ctx.lineWidth = 3 * getPlayerScale();
      ctx.lineCap = "round";
      ctx.lineJoin = "round";

      ctx.beginPath();
      ctx.moveTo(x, torsoBottom);
      ctx.lineTo(x - 10 * scale, footY);
      ctx.stroke();

      ctx.beginPath();
      ctx.moveTo(x, torsoBottom);
      ctx.lineTo(x + 10 * scale, footY);
      ctx.stroke();

      ctx.beginPath();
      ctx.moveTo(x, torsoTop);
      ctx.lineTo(x, torsoBottom);
      ctx.stroke();

      ctx.beginPath();
      ctx.moveTo(x, player.y);
      ctx.lineTo(x - 10 * scale, player.y - 10 * scale);
      ctx.stroke();

      ctx.beginPath();
      ctx.moveTo(x, player.y);
      ctx.lineTo(x + 10 * scale, player.y - 10 * scale);
      ctx.stroke();

      ctx.beginPath();
      ctx.arc(x, headY, 10 * scale, 0, Math.PI * 2);
      ctx.stroke();

      ctx.restore();

      drawHeadAccessory(player, x, headY, scale);
      drawHandProp(player, x + 10 * scale, player.y - 10 * scale, scale);
      drawShoes(player, x, footY, scale);
    }

    function drawHeadAccessory(player, x, headY, scale) {
      ctx.save();
      ctx.lineJoin = "round";

      if (player.accessories.head === "crown") {
        ctx.fillStyle = "#f4c542";
        ctx.strokeStyle = "#8a5a00";
        ctx.lineWidth = 1.5 * scale;
        ctx.beginPath();
        ctx.moveTo(x - 12 * scale, headY - 9 * scale);
        ctx.lineTo(x - 11 * scale, headY - 20 * scale);
        ctx.lineTo(x - 4 * scale, headY - 13 * scale);
        ctx.lineTo(x, headY - 22 * scale);
        ctx.lineTo(x + 5 * scale, headY - 13 * scale);
        ctx.lineTo(x + 11 * scale, headY - 20 * scale);
        ctx.lineTo(x + 12 * scale, headY - 9 * scale);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
      } else if (player.accessories.head === "cap") {
        ctx.fillStyle = "#c52b2b";
        ctx.beginPath();
        ctx.arc(x, headY - 5 * scale, 11 * scale, Math.PI, Math.PI * 2);
        ctx.lineTo(x + 12 * scale, headY - 2 * scale);
        ctx.lineTo(x - 12 * scale, headY - 2 * scale);
        ctx.closePath();
        ctx.fill();
      } else if (player.accessories.head === "moustache") {
        ctx.fillStyle = "#342018";
        ctx.beginPath();
        ctx.ellipse(x, headY + 3 * scale, 11 * scale, 4 * scale, 0, 0, Math.PI * 2);
        ctx.fill();
      }

      ctx.restore();
    }

    function drawHandProp(player, handX, handY, scale) {
      const item = player.accessories.hand;
      if (!item) return;

      ctx.save();
      ctx.lineCap = "round";

      if (item === "cross") {
        ctx.strokeStyle = "#c49a50";
        ctx.lineWidth = 4 * scale;
        ctx.beginPath();
        ctx.moveTo(handX, handY - 12 * scale);
        ctx.lineTo(handX, handY + 10 * scale);
        ctx.moveTo(handX - 7 * scale, handY - 5 * scale);
        ctx.lineTo(handX + 7 * scale, handY - 5 * scale);
        ctx.stroke();
      } else if (item === "fishing") {
        ctx.strokeStyle = "#9b6c32";
        ctx.lineWidth = 2.5 * scale;
        ctx.beginPath();
        ctx.moveTo(handX, handY);
        ctx.lineTo(handX + 7 * scale, handY - 30 * scale);
        ctx.stroke();

        ctx.strokeStyle = "#ddd";
        ctx.lineWidth = scale;
        ctx.beginPath();
        ctx.moveTo(handX + 7 * scale, handY - 30 * scale);
        ctx.lineTo(handX + 15 * scale, handY - 10 * scale);
        ctx.stroke();
      } else if (item === "sword") {
        ctx.fillStyle = "#cbd7df";
        ctx.strokeStyle = "#56636d";
        ctx.lineWidth = scale;
        ctx.beginPath();
        ctx.moveTo(handX - 3 * scale, handY);
        ctx.lineTo(handX, handY - 32 * scale);
        ctx.lineTo(handX + 3 * scale, handY);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
      } else if (item === "shield") {
        ctx.fillStyle = "#23618b";
        ctx.strokeStyle = "#d0ad5b";
        ctx.lineWidth = 2 * scale;
        ctx.beginPath();
        ctx.moveTo(handX - 10 * scale, handY - 13 * scale);
        ctx.lineTo(handX + 10 * scale, handY - 13 * scale);
        ctx.lineTo(handX + 8 * scale, handY + 4 * scale);
        ctx.lineTo(handX, handY + 12 * scale);
        ctx.lineTo(handX - 8 * scale, handY + 4 * scale);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
      } else if (item === "wand") {
        ctx.strokeStyle = "#7545a6";
        ctx.lineWidth = 4 * scale;
        ctx.beginPath();
        ctx.moveTo(handX, handY + 10 * scale);
        ctx.lineTo(handX + 5 * scale, handY - 22 * scale);
        ctx.stroke();

        ctx.fillStyle = "#ffe07b";
        ctx.beginPath();
        ctx.arc(handX + 5 * scale, handY - 23 * scale, 4 * scale, 0, Math.PI * 2);
        ctx.fill();
      }

      ctx.restore();
    }

    function drawShoes(player, x, footY, scale) {
      const type = player.accessories.legs;
      if (!type) return;

      ctx.save();

      for (const foot of [
        { x: x - 10 * scale, angle: 30 },
        { x: x + 10 * scale, angle: -30 }
      ]) {
        ctx.save();
        ctx.translate(foot.x, footY);
        ctx.rotate(foot.angle * Math.PI / 180);

        ctx.fillStyle = type === "boots" ? "#74461f" : "#e7e9e9";
        ctx.strokeStyle = "#333";
        ctx.lineWidth = scale;
        ctx.beginPath();
        ctx.roundRect(-4 * scale, -5 * scale, 16 * scale, 9 * scale, 2 * scale);
        ctx.fill();
        ctx.stroke();

        if (type === "cleats") {
          ctx.fillStyle = "#333";
          ctx.fillRect(0, 3 * scale, 2 * scale, 4 * scale);
          ctx.fillRect(7 * scale, 3 * scale, 2 * scale, 4 * scale);
        }

        ctx.restore();
      }

      ctx.restore();
    }

    function drawPlayers() {
      drawPlayer(players[0], 0);
      if (gameMode !== "single") drawPlayer(players[1], 1);
    }

    function drawBombs() {
      if (!hasBombs(levels[currentLevel].type)) return;

      for (const bomb of bombs) {
        ctx.save();
        ctx.shadowColor = "#ff5b36";
        ctx.shadowBlur = 12;
        ctx.fillStyle = "#202020";
        ctx.strokeStyle = "#ff5b36";
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.arc(bomb.x, bomb.y, bomb.radius, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();

        ctx.shadowBlur = 0;
        ctx.strokeStyle = "#f6bd60";
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.moveTo(bomb.x + 7, bomb.y - 14);
        ctx.quadraticCurveTo(bomb.x + 13, bomb.y - 25, bomb.x + 20, bomb.y - 23);
        ctx.stroke();

        // Villogó kanóc szikra
        ctx.fillStyle = performance.now() % 400 < 200 ? "#ffea00" : "#ff4500";
        ctx.beginPath();
        ctx.arc(bomb.x + 20, bomb.y - 23, 3.5, 0, Math.PI * 2);
        ctx.fill();

        ctx.restore();
      }
    }

    function drawJellyfish() {
      if (!hasJellyfish(levels[currentLevel].type)) return;

      const t = performance.now() / 500;

      for (const jelly of jellyfish) {
        const y = jelly.y + Math.sin(t + jelly.phase) * 8;
        const r = jelly.radius;

        ctx.save();
        ctx.shadowColor = "#e88bff";
        ctx.shadowBlur = 14;
        ctx.fillStyle = "rgba(218,112,255,.88)";
        ctx.beginPath();
        ctx.arc(jelly.x, y, r, Math.PI, 0);
        ctx.lineTo(jelly.x + r, y + 9);
        ctx.lineTo(jelly.x - r, y + 9);
        ctx.closePath();
        ctx.fill();

        ctx.shadowBlur = 0;
        ctx.strokeStyle = "#efb6ff";
        ctx.lineWidth = 4;

        for (let i = -2; i <= 2; i++) {
          const x = jelly.x + i * 8;
          ctx.beginPath();
          ctx.moveTo(x, y + 8);
          ctx.quadraticCurveTo(x + Math.sin(t + i) * 4, y + 20, x, y + 30);
          ctx.stroke();
        }

        ctx.restore();
      }
    }

    const powerUpTypes = [
      { name: "Gem stone", emoji: "💎", weight: 1 / 3 },
      { name: "Snowflake", emoji: "❄️", weight: 1 / 7 },
      { name: "Snail", emoji: "🐌", weight: 1 / 3 },
      { name: "Lightning mood", emoji: "⚡", weight: 1 / 4 },
      { name: "Magnet", emoji: "🧲", weight: 1 / 7 },
      { name: "Shield", emoji: "🛡️", weight: 1 / 6 },
      { name: "Elephant", emoji: "🐘", weight: 1 / 3, versusOnly: true },
      { name: "Mouse", emoji: "🐭", weight: 1 / 3, versusOnly: true },
      { name: "Beer mugs", emoji: "🍻", weight: 1 / 3, versusOnly: true }
    ];

    function choosePowerUp() {
      const available = powerUpTypes.filter(
        item => !item.versusOnly || gameMode === "versus"
      );
      const totalWeight = available.reduce((sum, item) => sum + item.weight, 0);
      let random = Math.random() * totalWeight;

      for (const item of available) {
        random -= item.weight;
        if (random <= 0) return item;
      }

      return available[available.length - 1];
    }

    function spawnPowerUp() {
      if (!gameStarted || paused || gameOver || powerUps.length >= maxPowerUps) return;

      powerUps.push({
        ...choosePowerUp(),
        x: 40 + Math.random() * Math.max(1, width - 80),
        y: 100 + Math.random() * Math.max(1, height - 180),
        size: 46,
        expiresAt: performance.now() + 4500
      });

      schedulePowerUp();
    }

    function schedulePowerUp() {
      clearTimeout(powerUpSpawnTimeout);
      if (!gameStarted || paused || gameOver) return;

      powerUpSpawnTimeout = setTimeout(() => {
        if (powerUps.length < maxPowerUps) spawnPowerUp();
        else schedulePowerUp();
      }, 2500 + Math.random() * 2500);
    }

    function drawPowerUps() {
      const now = performance.now();

      for (let i = powerUps.length - 1; i >= 0; i--) {
        const item = powerUps[i];

        if (now >= item.expiresAt) {
          powerUps.splice(i, 1);
          continue;
        }

        ctx.save();
        ctx.font = `${item.size}px "Apple Color Emoji", "Segoe UI Emoji", sans-serif`;
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        ctx.shadowColor = "#fff";
        ctx.shadowBlur = 12;
        ctx.fillText(item.emoji, item.x, item.y);
        ctx.restore();
      }
    }

    function applySizeEffect(playerIndex, multiplier, duration) {
      clearTimeout(sizeEffectTimeouts[playerIndex]);
      players[playerIndex].sizeMultiplier = multiplier;

      sizeEffectTimeouts[playerIndex] = setTimeout(() => {
        players[playerIndex].sizeMultiplier = 1;
        sizeEffectTimeouts[playerIndex] = null;
      }, duration);
    }

    function activatePowerUp(powerUp, playerIndex) {
      const now = performance.now();
      const playerName = playerIndex === 0 ? "1. játékos" : "2. játékos";
      const opponentIndex = playerIndex === 0 ? 1 : 0;

      playSound("powerup");
      spawnParticles(players[playerIndex].x, players[playerIndex].y, "#1BFD9C", 14);

      switch (powerUp.name) {
        case "Gem stone":
          addPoint(playerIndex, 5);
          spawnFloatingText(players[playerIndex].x, players[playerIndex].y - 25, "+5 💎", "#60efff");
          showPowerUpNotice(`💎 ${playerName} +5 pontot kapott!`);
          break;

        case "Snowflake":
          if (gameMode === "versus") {
            freezeUntil[opponentIndex] = Math.max(freezeUntil[opponentIndex], now) + 3000;
            fishFreezeUntil = Math.max(fishFreezeUntil, now) + 3000;
          } else {
            fishFreezeUntil = Math.max(fishFreezeUntil, now) + 3000;
          }
          showPowerUpNotice("❄️ A halak 3 másodpercre megfagytak!");
          break;

        case "Snail":
          if (gameMode === "versus") {
            slowUntil[opponentIndex] = Math.max(slowUntil[opponentIndex], now) + 5000;
          } else {
            fishSlowUntil = Math.max(fishSlowUntil, now) + 5000;
          }
          showPowerUpNotice("🐌 Lassítás aktiválva!");
          break;

        case "Lightning mood":
          speedUntil[playerIndex] = Math.max(speedUntil[playerIndex], now) + 4000;
          showPowerUpNotice(`⚡ ${playerName} gyorsabb lett!`);
          break;

        case "Magnet":
          magnetUntil[playerIndex] = Math.max(magnetUntil[playerIndex], now) + 6000;
          showPowerUpNotice(`🧲 ${playerName} mágnest kapott!`);
          break;

        case "Elephant":
          applySizeEffect(playerIndex, 1.7, 4000);
          showPowerUpNotice("🐘 Megnövekedtél!");
          break;

        case "Mouse":
          applySizeEffect(opponentIndex, .5, 4000);
          showPowerUpNotice("🐭 Az ellenfél kisebb lett!");
          break;

        case "Beer mugs":
          controlsReversedUntil[opponentIndex] =
            Math.max(controlsReversedUntil[opponentIndex], now) + 3500;
          showPowerUpNotice("🍻 Az ellenfél irányítása megfordult!");
          break;

        case "Shield":
          // Javítva: a felvevő játékos kapja a pajzsot!
          shieldUntil[playerIndex] =
            Math.max(shieldUntil[playerIndex], now) + 5000;
          showPowerUpNotice(`🛡️ ${playerName} pajzsot kapott!`);
          break;
      }
    }

    function registerCatchCombo(playerIndex, x, y) {
      const now = performance.now();
      if (now - lastCatchAt[playerIndex] < 1800) {
        comboCount[playerIndex]++;
      } else {
        comboCount[playerIndex] = 1;
      }
      lastCatchAt[playerIndex] = now;

      const comboEl = document.getElementById("comboNotice");
      if (comboCount[playerIndex] >= 3) {
        const bonus = Math.floor(comboCount[playerIndex] / 3);
        comboEl.textContent = `🔥 Kombó x${comboCount[playerIndex]}! (+${bonus} bónusz pont)`;
        addPoint(playerIndex, bonus, true);
        spawnFloatingText(x, y - 40, `Kombó x${comboCount[playerIndex]}!`, "#ff9f1c");
      } else {
        comboEl.textContent = "";
      }
    }

    function addPoint(playerIndex, points, isBonus = false) {
      if (gameOver) return;

      if (gameMode === "versus") {
        playerScores[playerIndex] += points;
        if (playerScores[playerIndex] >= 35) endGame(true);
      } else {
        score += points;
        if (score >= levels[currentLevel].target) endGame(true);
      }

      updateScoreboard();
    }

    function checkLevelTimeout() {
      const level = levels[currentLevel];
      if (!level.timeLimit || gameOver) return;

      levelElapsedMs = performance.now() - levelStartedAt;

      if (levelElapsedMs >= level.timeLimit * 1000 && score < level.target) {
        endGame(false, "Lejárt az idő! Próbáld újra a pályát.");
      }
    }

    function loseLife() {
      if (gameMode === "versus" || gameOver) return;

      lives = Math.max(0, lives - 1);
      updateScoreboard();

      if (lives <= 0) {
        endGame(false, "Elfogytak az életeid! Próbáld újra a pályát.");
      }
    }

    function checkHazardCollisions() {
      if (gameMode === "versus") return;

      const now = performance.now();
      const type = levels[currentLevel].type;

      for (const player of getActivePlayers()) {
        const index = player === players[0] ? 0 : 1;

        if (hasBombs(type)) {
          for (const bomb of bombs) {
            const distance = Math.hypot(player.x - bomb.x, player.y - bomb.y);

            if (
              distance < bomb.radius + getPlayerSize(player) * .35 &&
              now >= bombCooldown[index] &&
              !isShielded(index)
            ) {
              playSound("bomb");
              spawnParticles(bomb.x, bomb.y, "#ff5b36", 18);
              spawnFloatingText(player.x, player.y - 25, "-1 ❤️", "#ff4d4d");
              loseLife();
              if (gameOver) return;

              slowUntil[index] = Math.max(slowUntil[index], now) + 2000;
              bombCooldown[index] = now + 1400;
              showPowerUpNotice("💣 Bomba! 1 élet elveszett, 2 mp lassítás.");
              break;
            }
          }
        }

        if (hasJellyfish(type)) {
          for (const jelly of jellyfish) {
            const jellyY = jelly.y + Math.sin(now / 500 + jelly.phase) * 8;

            if (
              Math.hypot(player.x - jelly.x, player.y - jellyY) <
                jelly.radius + getPlayerSize(player) * .4 &&
              now >= jellyCooldown[index] &&
              !isShielded(index)
            ) {
              playSound("bomb");
              spawnParticles(jelly.x, jellyY, "#e88bff", 12);
              slowUntil[index] = Math.max(slowUntil[index], now) + 2000;
              jellyCooldown[index] = now + 1800;
              showPowerUpNotice("🪼 Medúza! 2 mp lassítás.");
              break;
            }
          }
        }
      }
    }

    function checkCollision() {
      const now = performance.now();

      for (const fish of fishes) {
        for (const player of getActivePlayers()) {
          const playerIndex = player === players[0] ? 0 : 1;
          const distance = Math.hypot(fish.x - player.x, fish.y - player.y);

          if (now < magnetUntil[playerIndex] && distance < 190) {
            const d = distance || 1;
            fish.x += (player.x - fish.x) / d * 2.8;
            fish.y += (player.y - fish.y) / d * 2.8;
          }

          if (distance < fish.size / 2 + getPlayerSize(player) / 2) {
            playSound("catch");
            spawnParticles(fish.x, fish.y, "#00b4ff", 8);
            spawnFloatingText(fish.x, fish.y - 15, "+1", "#80e5ff");

            fish.x = Math.random() * Math.max(1, width - fish.size);
            fish.y = Math.random() * Math.max(1, height - fish.size);
            totalCaughtFish++;
            addPoint(playerIndex, 1);
            registerCatchCombo(playerIndex, player.x, player.y);
            if (gameOver) return;
            break;
          }
        }
      }

      for (const fish of rareFishes) {
        if (!fish.visible) continue;

        for (const player of getActivePlayers()) {
          const playerIndex = player === players[0] ? 0 : 1;

          if (
            Math.hypot(fish.x - player.x, fish.y - player.y) <
            fish.size / 2 + getPlayerSize(player) / 2
          ) {
            playSound("rare");
            spawnParticles(fish.x, fish.y, "#ffd700", 12);
            spawnFloatingText(fish.x, fish.y - 15, "+2", "#ffd700");

            fish.visible = false;
            totalCaughtFish++;
            addPoint(playerIndex, 2);
            registerCatchCombo(playerIndex, player.x, player.y);

            setTimeout(() => {
              if (!gameStarted || gameOver) return;

              fish.x = Math.random() * Math.max(1, width - fish.size);
              fish.y = Math.random() * Math.max(1, height - fish.size);
              fish.directionX = Math.random() < .5 ? -1 : 1;
              fish.directionY = Math.random() < .5 ? -1 : 1;
              fish.visible = true;
            }, 1500);

            if (gameOver) return;
            break;
          }
        }
      }

      if (goldenFish && goldenFish.visible) {
        for (const player of getActivePlayers()) {
          const playerIndex = player === players[0] ? 0 : 1;

          if (
            Math.hypot(goldenFish.x - player.x, goldenFish.y - player.y) <
            goldenFish.size / 2 + getPlayerSize(player) / 2
          ) {
            playSound("rare");
            spawnParticles(goldenFish.x, goldenFish.y, "#ffe600", 22);
            spawnFloatingText(goldenFish.x, goldenFish.y - 20, "+10 🌟", "#ffe600");

            goldenFish.visible = false;
            totalCaughtFish++;
            addPoint(playerIndex, 10);
            registerCatchCombo(playerIndex, player.x, player.y);
            showPowerUpNotice("🌟 Aranyhal! +10 pont");
            if (gameOver) return;
            break;
          }
        }
      }

      for (let i = powerUps.length - 1; i >= 0; i--) {
        for (const player of getActivePlayers()) {
          const playerIndex = player === players[0] ? 0 : 1;
          const powerUp = powerUps[i];

          if (
            Math.hypot(powerUp.x - player.x, powerUp.y - player.y) <
            powerUp.size / 2 + getPlayerSize(player) / 2
          ) {
            powerUps.splice(i, 1);
            activatePowerUp(powerUp, playerIndex);
            break;
          }
        }
      }

      checkHazardCollisions();
    }

    function scheduleGoldenFish() {
      clearTimeout(goldenFishTimeout);
      if (!gameStarted || paused || gameOver) return;

      goldenFishTimeout = setTimeout(() => {
        if (gameStarted && !paused && !gameOver) {
          goldenFish = createGoldenFish();
          showPowerUpNotice("🌟 Aranyhal jelent meg! Kapd el!");
        }
        scheduleGoldenFish();
      }, 12000 + Math.random() * 8000);
    }

    function gameLoop() {
      if (!gameStarted || paused || gameOver) return;

      ctx.clearRect(0, 0, width, height);
      ctx.fillStyle = [4, 7].includes(currentLevel)
        ? "rgba(25, 45, 25, .22)"
        : "rgba(0, 31, 63, .18)";
      ctx.fillRect(0, 0, width, height);

      fishes.forEach(fish => {
        fish.move();
        fish.draw();
      });

      rareFishes.forEach(fish => {
        fish.move();
        fish.draw();
      });

      movePlayers();

      if (goldenFish && goldenFish.visible) {
        goldenFish.move();
        goldenFish.draw();
      }

      drawPowerUps();
      drawBombs();
      drawJellyfish();
      drawPlayers();
      updateAndDrawEffects();
      checkCollision();

      if (!gameOver) {
        animationFrameId = requestAnimationFrame(gameLoop);
      }
    }

    function setThemeForLevel(levelIndex) {
      document.body.classList.toggle("swamp-theme", [4, 7].includes(levelIndex));
    }

    function clearPowerUpEffects() {
      freezeUntil = [0, 0];
      slowUntil = [0, 0];
      speedUntil = [0, 0];
      controlsReversedUntil = [0, 0];
      shieldUntil = [0, 0];
      magnetUntil = [0, 0];
      fishFreezeUntil = 0;
      fishSlowUntil = 0;
      powerUps.length = 0;
      bombs.length = 0;
      jellyfish.length = 0;
      particles.length = 0;
      floatingTexts.length = 0;

      clearTimeout(powerUpSpawnTimeout);
      clearTimeout(goldenFishTimeout);
      sizeEffectTimeouts.forEach(timeout => clearTimeout(timeout));
      sizeEffectTimeouts[0] = null;
      sizeEffectTimeouts[1] = null;

      players.forEach(player => player.sizeMultiplier = 1);
      document.getElementById("powerupNotice").textContent = "";
      document.getElementById("comboNotice").textContent = "";
    }

    function saveProgress() {
      try {
        localStorage.setItem("underwaterFishyProgress", JSON.stringify({
          unlockedLevels: [...unlockedLevels],
          completedLevels: [...completedLevels],
          gold,
          totalCaughtFish,
          ownedAccessories: [...ownedAccessories],
          playerColorIndexes,
          playerAccessoryIndexes
        }));
      } catch (_) {}
    }

    function loadProgress() {
      try {
        const data = JSON.parse(
          localStorage.getItem("underwaterFishyProgress") || "{}"
        );

        if (Array.isArray(data.unlockedLevels)) {
          data.unlockedLevels.forEach(i => {
            if (Number.isInteger(i) && i >= 0 && i < levels.length) {
              unlockedLevels.add(i);
            }
          });
        }

        if (Array.isArray(data.completedLevels)) {
          data.completedLevels.forEach(i => {
            if (Number.isInteger(i) && i >= 0 && i < levels.length) {
              completedLevels.add(i);
            }
          });
        }

        if (Number.isFinite(data.gold)) {
          gold = Math.max(0, data.gold);
        }

        if (Number.isFinite(data.totalCaughtFish)) {
          totalCaughtFish = Math.max(0, data.totalCaughtFish);
        }

        if (Array.isArray(data.ownedAccessories)) {
          data.ownedAccessories.forEach(id => ownedAccessories.add(id));
        }

        if (Array.isArray(data.playerColorIndexes) && data.playerColorIndexes.length === 2) {
          playerColorIndexes[0] = data.playerColorIndexes[0] % colorOptions.length;
          playerColorIndexes[1] = data.playerColorIndexes[1] % colorOptions.length;
        }

        if (Array.isArray(data.playerAccessoryIndexes) && data.playerAccessoryIndexes.length === 2) {
          Object.assign(playerAccessoryIndexes[0], data.playerAccessoryIndexes[0]);
          Object.assign(playerAccessoryIndexes[1], data.playerAccessoryIndexes[1]);
        }
      } catch (_) {}
    }

    function endGame(success, reason = "") {
      if (gameOver) return;

      gameOver = true;
      stopTimer();
      clearTimeout(powerUpSpawnTimeout);
      clearTimeout(goldenFishTimeout);
      powerUps.length = 0;

      if (success) playSound("win");

      if (success && gameMode !== "versus") {
        const firstCompletion = !completedLevels.has(currentLevel);
        completedLevels.add(currentLevel);

        if (firstCompletion) gold += levels[currentLevel].reward;
        if (currentLevel + 1 < levels.length) unlockedLevels.add(currentLevel + 1);

        saveProgress();

        const rewardText = firstCompletion
          ? `Jutalmad: ${levels[currentLevel].reward} arany 🪙`
          : "Ezt a pályát már teljesítetted.";

        showMessage(`Pálya teljesítve! 🎉<br>${rewardText}`);
      } else if (!success && gameMode !== "versus") {
        saveProgress();
        showMessage(reason || "Pálya sikertelen!");
      } else if (gameMode === "versus") {
        saveProgress();
        const winner = playerScores[0] === playerScores[1]
          ? "Döntetlen! 🤝"
          : playerScores[0] > playerScores[1]
            ? "Az 1. játékos nyert! 🏆"
            : "A 2. játékos nyert! 🏆";

        showMessage(
          `${winner}<br>1. játékos: ${playerScores[0]} pont<br>2. játékos: ${playerScores[1]} pont`
        );
      }

      updateScoreboard();

      setTimeout(() => {
        if (gameOver) showLevelScreen();
      }, 1800);
    }

    function startSelectedLevel(levelIndex) {
      if (!unlockedLevels.has(levelIndex)) return;

      currentLevel = levelIndex;
      selectedLevel = levelIndex;
      setThemeForLevel(currentLevel);

      gameStarted = true;
      gameOver = false;
      paused = false;
      score = 0;
      playerScores = [0, 0];
      goldenFish = null;

      clearPowerUpEffects();
      initializePlayers();
      setupLevelHazards();
      updateScoreboard();
      showMessage("");
      resetTimer();

      document.getElementById("start-area").style.display = "none";
      hidePanels();
      document.getElementById("pauseResume").textContent = "⏸️";

      if (musicEnabled) music.play().catch(() => {});
      gameLoop();
      startTimer();
      schedulePowerUp();
      scheduleGoldenFish();
    }

    function resetGame() {
      if (!gameStarted) return;

      if (animationFrameId !== null) {
        cancelAnimationFrame(animationFrameId);
      }
      animationFrameId = null;

      clearPowerUpEffects();
      score = 0;
      playerScores = [0, 0];
      gameOver = false;
      paused = false;
      goldenFish = null;

      initializePlayers();
      setupLevelHazards();
      updateScoreboard();
      showMessage("");
      resetTimer();

      fishes.forEach(fish => {
        fish.x = Math.random() * Math.max(1, width - fish.size);
        fish.y = Math.random() * Math.max(1, height - fish.size);
      });

      resetRareFishes();
      document.getElementById("pauseResume").textContent = "⏸️";
      gameLoop();
      startTimer();
      schedulePowerUp();
      scheduleGoldenFish();
    }

    function stopCurrentGame() {
      if (animationFrameId !== null) {
        cancelAnimationFrame(animationFrameId);
      }

      animationFrameId = null;
      stopTimer();
      clearPowerUpEffects();
      gameStarted = false;
      paused = false;
      gameOver = false;
      goldenFish = null;
      music.pause();
    }

    function hidePanels() {
      ["skin-screen", "level-screen", "shop-screen", "achievement-screen"]
        .forEach(id => {
          document.getElementById(id).hidden = true;
        });
    }

    function showMenu() {
      stopCurrentGame();
      document.body.classList.remove("swamp-theme");
      document.getElementById("start-area").style.display = "flex";
      hidePanels();
      showMessage("");
      ctx.clearRect(0, 0, width, height);
    }

    function showSkinScreen() {
      document.getElementById("start-area").style.display = "none";
      hidePanels();
      document.getElementById("skin-screen").hidden = false;

      const multiplayer = gameMode !== "single";
      document.getElementById("player-select-1").hidden = !multiplayer;

      document.querySelectorAll(".multiplayer-hint").forEach(hint => {
        hint.hidden = !multiplayer;
      });

      document.getElementById("single-player-hint").style.display =
        multiplayer ? "none" : "block";

      updateAllPreviews();
    }

    function showLevelScreen() {
      document.getElementById("start-area").style.display = "none";
      hidePanels();
      document.getElementById("level-screen").hidden = false;
      renderLevels();
    }

    function renderLevels() {
      const container = document.getElementById("levelStops");
      container.innerHTML = "";

      const positions = [
        [85, 80], [76, 68], [66, 77], [58, 56], [48, 62],
        [40, 45], [31, 53], [25, 33], [17, 42], [9, 18]
      ];

      levels.forEach((level, index) => {
        const [left, top] = positions[index];
        const button = document.createElement("button");

        button.className = "level-stop";
        button.textContent = String(index + 1);
        button.style.left = left + "%";
        button.style.top = top + "%";
        button.title = level.name;

        if (!unlockedLevels.has(index)) {
          button.classList.add("locked");
          button.disabled = true;
        }

        if (completedLevels.has(index)) button.classList.add("completed");
        if (selectedLevel === index) button.classList.add("selected");

        button.addEventListener("click", () => {
          if (!unlockedLevels.has(index)) return;
          selectedLevel = index;
          renderLevels();
        });

        container.appendChild(button);
      });

      const list = document.getElementById("levelList");

      list.innerHTML = levels.map((level, index) => `
        <button data-level="${index}" ${unlockedLevels.has(index) ? "" : "disabled"}>
          ${index + 1}. ${level.name.replace(/^\d+\.\s*/, "")}
          ${completedLevels.has(index) ? "✓" : unlockedLevels.has(index) ? "" : "🔒"}
        </button>
      `).join("");

      list.querySelectorAll("[data-level]").forEach(button => {
        button.addEventListener("click", () => {
          selectedLevel = Number(button.dataset.level);
          renderLevels();
        });
      });

      document.getElementById("playLevelButton").disabled =
        !unlockedLevels.has(selectedLevel);

      const level = levels[selectedLevel];
      document.getElementById("levelInstruction").textContent =
        `Kiválasztva: ${level.name} — cél: ${level.target} pont` +
        (level.timeLimit ? `, időlimit: ${level.timeLimit} mp` : "") +
        ([4, 7].includes(selectedLevel) ? " — MOCSÁR TÉMA" : "");
    }

    function renderShop() {
      document.getElementById("shopGold").textContent = gold;

      document.getElementById("shopGrid").innerHTML =
        accessoryShop.map(item => {
          const owned = ownedAccessories.has(item.id);

          return `
            <div class="shop-item">
              <div class="preview">${item.emoji}</div>
              <strong>${item.name}</strong>
              <p>${owned ? "Feloldva" : `${item.price} 🪙`}</p>
              <button data-buy="${item.id}" ${owned || gold < item.price ? "disabled" : ""}>
                ${owned ? "Feloldva" : "Megvásárlás"}
              </button>
            </div>
          `;
        }).join("");

      document.querySelectorAll("[data-buy]").forEach(button => {
        button.addEventListener("click", () => {
          const item = accessoryShop.find(
            entry => entry.id === button.dataset.buy
          );

          if (!item || ownedAccessories.has(item.id) || gold < item.price) return;

          gold -= item.price;
          ownedAccessories.add(item.id);
          saveProgress();
          renderShop();
          updateAllPreviews();
        });
      });
    }

    function renderAchievements() {
      document.getElementById("achievementCount").textContent = completedLevels.size;
      document.getElementById("totalFishCount").textContent = totalCaughtFish;

      const badges = [
        { title: "Első lépés", desc: "Teljesítsd az 1. pályát!", icon: "🐟", unlocked: completedLevels.has(0) },
        { title: "Tűzszerész", desc: "Éld túl a 2. bombás pályát!", icon: "💣", unlocked: completedLevels.has(1) },
        { title: "Mocsárjáró", desc: "Teljesítsd az 5. mocsaras pályát!", icon: "🐊", unlocked: completedLevels.has(4) },
        { title: "Kincsvadász", desc: "Gyűjts össze legalább 50 aranyat vagy 3 kiegészítőt!", icon: "👑", unlocked: gold >= 50 || ownedAccessories.size >= 3 },
        { title: "Mesterhorgász", desc: "Fogj ki összesen 100 halat!", icon: "🎣", unlocked: totalCaughtFish >= 100 },
        { title: "Óceán ura", desc: "Teljesítsd mind a 10 pályát!", icon: "🏆", unlocked: completedLevels.size >= 10 }
      ];

      document.getElementById("achievementGrid").innerHTML = badges.map(b => `
        <div class="achievement-item ${b.unlocked ? "unlocked" : "locked"}">
          <div class="preview">${b.icon}</div>
          <strong>${b.title}</strong>
          <p style="font-size:12px; margin:6px 0;">${b.desc}</p>
          <span style="font-size:11px; font-weight:bold;">${b.unlocked ? "Feloldva ✓" : "Zárolva 🔒"}</span>
        </div>
      `).join("");
    }

    function buildAccessorySelectors() {
      document.querySelectorAll(".accessory-selectors").forEach(container => {
        const playerIndex = Number(container.dataset.accessoryPlayer);

        container.innerHTML = Object.keys(accessoryOptions).map(slot => `
          <div class="accessory-row">
            <span class="accessory-label">${slotNames[slot]}</span>
            <button class="accessory-arrow" data-player="${playerIndex}" data-slot="${slot}" data-step="-1">←</button>
            <span class="accessory-name" id="accessory-name-${playerIndex}-${slot}"></span>
            <button class="accessory-arrow" data-player="${playerIndex}" data-slot="${slot}" data-step="1">→</button>
          </div>
        `).join("");
      });

      document.querySelectorAll(".accessory-arrow").forEach(button => {
        button.addEventListener("click", () => {
          changeAccessory(
            Number(button.dataset.player),
            button.dataset.slot,
            Number(button.dataset.step)
          );
        });
      });
    }

    function updatePlayerSkinPreview(playerIndex) {
      const preview = document.getElementById(`preview-character-${playerIndex}`);
      const color = colorOptions[playerColorIndexes[playerIndex]];

      ["head", "body", "legs"].forEach(part => {
        preview.style.setProperty(`--${part}-color`, color.color);
      });

      document.getElementById(`swatch-${playerIndex}`).style.backgroundColor =
        color.color;

      document.getElementById(`skin-name-${playerIndex}`).textContent =
        `Egységes szín: ${color.name}`;

      const selected = {};

      Object.keys(accessoryOptions).forEach(slot => {
        const item =
          accessoryOptions[slot][playerAccessoryIndexes[playerIndex][slot]];

        selected[slot] =
          item.id && ownedAccessories.has(item.id) ? item.id : null;

        const label =
          document.getElementById(`accessory-name-${playerIndex}-${slot}`);

        if (label) {
          label.textContent =
            item.id && !ownedAccessories.has(item.id)
              ? `${item.name} 🔒`
              : item.name;
        }
      });

      preview.querySelectorAll("[data-headwear]").forEach(el => {
        el.classList.toggle("visible", el.dataset.headwear === selected.head);
      });

      preview.querySelectorAll("[data-hand-prop]").forEach(el => {
        el.classList.toggle("visible", el.dataset.handProp === selected.hand);
      });

      preview.querySelectorAll("[data-shoe]").forEach(el => {
        el.classList.toggle("visible", el.dataset.shoe === selected.legs);
      });
    }

    function updateAllPreviews() {
      updatePlayerSkinPreview(0);
      updatePlayerSkinPreview(1);
    }

    function changePlayerColor(playerIndex, step) {
      playerColorIndexes[playerIndex] =
        (playerColorIndexes[playerIndex] + step + colorOptions.length) %
        colorOptions.length;

      updatePlayerSkinPreview(playerIndex);
      saveProgress();
    }

    function changeAccessory(playerIndex, slot, step) {
      const options = accessoryOptions[slot];
      let next = playerAccessoryIndexes[playerIndex][slot];

      for (let count = 0; count < options.length; count++) {
        next = (next + step + options.length) % options.length;
        const candidate = options[next];

        if (!candidate.id || ownedAccessories.has(candidate.id)) {
          playerAccessoryIndexes[playerIndex][slot] = next;
          updatePlayerSkinPreview(playerIndex);
          saveProgress();
          return;
        }
      }

      playerAccessoryIndexes[playerIndex][slot] = 0;
      updatePlayerSkinPreview(playerIndex);
      saveProgress();
    }

    function applySelectedAppearance() {
      players.forEach((player, index) => {
        player.color = colorOptions[playerColorIndexes[index]].color;
        player.accessories = {};

        Object.keys(accessoryOptions).forEach(slot => {
          const item = accessoryOptions[slot][playerAccessoryIndexes[index][slot]];
          player.accessories[slot] =
            item.id && ownedAccessories.has(item.id) ? item.id : null;
        });
      });
    }

    function initializePlayers() {
      players[0].x = width / 3;
      players[0].y = height / 2;
      players[1].x = 2 * width / 3;
      players[1].y = height / 2;

      players.forEach(player => {
        player.keys = {};
        player.sizeMultiplier = 1;
      });

      applySelectedAppearance();
      sizeEffectTimeouts.forEach(timeout => clearTimeout(timeout));
      sizeEffectTimeouts[0] = sizeEffectTimeouts[1] = null;
    }

    document.getElementById("onePlayerChoice")
      .addEventListener("click", () => selectMode("single"));

    document.getElementById("twoPlayerChoice")
      .addEventListener("click", () => selectMode("coop"));

    document.getElementById("versusChoice")
      .addEventListener("click", () => selectMode("versus"));

    function selectMode(mode) {
      gameMode = mode;

      document.querySelectorAll(".choice").forEach(choice => {
        choice.classList.remove("selected");
      });

      const ids = {
        single: "onePlayerChoice",
        coop: "twoPlayerChoice",
        versus: "versusChoice"
      };

      document.getElementById(ids[mode]).classList.add("selected");
      updateScoreboard();
    }

    document.getElementById("startButton")
      .addEventListener("click", showSkinScreen);

    document.getElementById("continueButton").addEventListener("click", () => {
      applySelectedAppearance();
      saveProgress();
      showLevelScreen();
    });

    document.getElementById("playLevelButton").addEventListener("click", () => {
      startSelectedLevel(selectedLevel);
    });

    document.getElementById("levelsBackButton")
      .addEventListener("click", showMenu);

    document.getElementById("levelsButton")
      .addEventListener("click", showLevelScreen);

    document.getElementById("shopButton").addEventListener("click", () => {
      document.getElementById("start-area").style.display = "none";
      hidePanels();
      document.getElementById("shop-screen").hidden = false;
      renderShop();
    });

    document.getElementById("shopBackButton")
      .addEventListener("click", showMenu);

    document.getElementById("achievementsButton").addEventListener("click", () => {
      document.getElementById("start-area").style.display = "none";
      hidePanels();
      document.getElementById("achievement-screen").hidden = false;
      renderAchievements();
    });

    document.getElementById("achievementBackButton")
      .addEventListener("click", showMenu);

    document.querySelectorAll(".color-arrow").forEach(button => {
      button.addEventListener("click", () => {
        changePlayerColor(
          Number(button.dataset.player),
          Number(button.dataset.step)
        );
      });
    });

    document.addEventListener("keydown", event => {
      if (!document.getElementById("skin-screen").hidden) {
        if (event.key.toLowerCase() === "a") {
          changePlayerColor(0, -1);
        } else if (event.key.toLowerCase() === "d") {
          changePlayerColor(0, 1);
        } else if (event.key === "ArrowLeft") {
          event.preventDefault();
          changePlayerColor(gameMode === "single" ? 0 : 1, -1);
        } else if (event.key === "ArrowRight") {
          event.preventDefault();
          changePlayerColor(gameMode === "single" ? 0 : 1, 1);
        } else if (event.key === "Enter") {
          document.getElementById("continueButton").click();
        }

        return;
      }

      if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", " "].includes(event.key)) {
        event.preventDefault();
      }

      if (["w", "a", "s", "d", "W", "A", "S", "D"].includes(event.key)) {
        players[0].keys[event.key.toLowerCase()] = true;
      }

      if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight"].includes(event.key)) {
        players[1].keys[event.key] = true;
      }
    });

    document.addEventListener("keyup", event => {
      if (["w", "a", "s", "d", "W", "A", "S", "D"].includes(event.key)) {
        players[0].keys[event.key.toLowerCase()] = false;
      }

      if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight"].includes(event.key)) {
        players[1].keys[event.key] = false;
      }
    });

    document.querySelectorAll(".touch-button").forEach(button => {
      const playerIndex = Number(button.dataset.player);
      const key = button.dataset.key;

      button.addEventListener("pointerdown", event => {
        event.preventDefault();
        players[playerIndex].keys[key] = true;
        button.setPointerCapture(event.pointerId);
      });

      const release = event => {
        event.preventDefault();
        players[playerIndex].keys[key] = false;
      };

      button.addEventListener("pointerup", release);
      button.addEventListener("pointercancel", release);
      button.addEventListener("lostpointercapture", release);
    });

    document.getElementById("musicToggle").addEventListener("click", () => {
      musicEnabled = !musicEnabled;
      document.getElementById("musicToggle").textContent =
        musicEnabled ? "🎵" : "🔇";

      if (musicEnabled && gameStarted && !paused) {
        music.play().catch(() => {});
      } else {
        music.pause();
      }
    });

    document.getElementById("pauseResume").addEventListener("click", () => {
      if (!gameStarted || gameOver) return;

      paused = !paused;

      if (paused) {
        pauseStartedAt = performance.now();
        document.getElementById("pauseResume").textContent = "▶️";
        stopTimer();
        clearTimeout(powerUpSpawnTimeout);
        clearTimeout(goldenFishTimeout);
        music.pause();
      } else {
        // Szünetben eltelt idő hozzáadása az időzítőkhöz
        const pauseDuration = performance.now() - pauseStartedAt;
        levelStartedAt += pauseDuration;
        fishFreezeUntil += pauseDuration;
        fishSlowUntil += pauseDuration;
        for (let i = 0; i < 2; i++) {
          freezeUntil[i] += pauseDuration;
          slowUntil[i] += pauseDuration;
          speedUntil[i] += pauseDuration;
          controlsReversedUntil[i] += pauseDuration;
          shieldUntil[i] += pauseDuration;
          magnetUntil[i] += pauseDuration;
        }
        powerUps.forEach(p => p.expiresAt += pauseDuration);
        if (goldenFish) goldenFish.expiresAt += pauseDuration;

        document.getElementById("pauseResume").textContent = "⏸️";
        startTimer();
        gameLoop();
        schedulePowerUp();
        scheduleGoldenFish();

        if (musicEnabled) music.play().catch(() => {});
      }
    });

    document.getElementById("resetGame").addEventListener("click", resetGame);
    document.getElementById("menuButton").addEventListener("click", showMenu);

    const bubblesContainer = document.getElementById("bubbles");

    for (let i = 0; i < 20; i++) {
      const bubble = document.createElement("div");
      bubble.className = "bubble";

      const size = Math.random() * 8 + 2;
      bubble.style.width = `${size}px`;
      bubble.style.height = `${size}px`;
      bubble.style.left = `${Math.random() * 100}%`;
      bubble.style.animationDelay = `${Math.random() * 10}s`;

      bubblesContainer.appendChild(bubble);
    }

    window.addEventListener("resize", resizeCanvas);

    buildAccessorySelectors();
    loadProgress();
    resizeCanvas();
    resetRareFishes();
    updateScoreboard();
    updateTimerDisplay();
    updateAllPreviews();
    renderLevels();
    renderShop();
  </script>
</body>
</html>
