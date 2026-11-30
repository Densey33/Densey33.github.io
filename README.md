<!DOCTYPE html>
<html lang="hu">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Underwater Fishy Game</title>

  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      height: 100vh;
      overflow: hidden;
      background: linear-gradient(to bottom, #0d3b66, #115c8b, #23a6d5);
      font-family: Arial, sans-serif;
    }

    [hidden] { display: none !important; }

    .plants {
      position: absolute;
      bottom: 0;
      width: 100%;
      height: 50%;
      background: linear-gradient(to top, #2e8b57, transparent);
      overflow: hidden;
      z-index: 0;
      pointer-events: none;
    }

    .plant {
      position: absolute;
      bottom: 0;
      width: 20px;
      background: linear-gradient(to top, #006400, #00ff7f);
      border-radius: 10px;
      opacity: 0.8;
      animation: sway 3s infinite ease-in-out;
    }

    @keyframes sway {
      0%, 100% { transform: translateX(0); }
      50% { transform: translateX(5px); }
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
      background: #654321;
      border-radius: 50% / 40%;
      opacity: 0.8;
    }

    .rock:nth-child(1) { left: 15%; width: 80px; height: 40px; }
    .rock:nth-child(2) { left: 50%; width: 60px; height: 25px; }
    .rock:nth-child(3) { left: 75%; width: 100px; height: 50px; }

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
      background: rgba(255, 255, 255, 0.7);
      opacity: 0.8;
      animation: rise 10s linear infinite;
    }

    @keyframes rise {
      0% { transform: translateY(0); opacity: 0.8; }
      100% { transform: translateY(-100vh); opacity: 0; }
    }

    #start-area {
      position: absolute;
      top: 50%;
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

    #startButton {
      font-size: 2rem;
      padding: 16px 32px;
      border-radius: 8px;
      background: linear-gradient(to bottom, #6366f1, #3b82f6);
      color: white;
      border: none;
      cursor: pointer;
      font-weight: bold;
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

    .d-1 { animation-delay: 0.1s; }
    .d-2 { animation-delay: 0.2s; }
    .d-3 { animation-delay: 0.3s; }
    .d-4 { animation-delay: 0.4s; }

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
      transition: background-color 0.3s;
      user-select: none;
    }

    .choice.selected,
    .choice:hover { background-color: #9f3fa8; }

    .choice.selected { outline: 2px solid #ffe66d; }

    button {
      --green: #1BFD9C;
      font-size: 15px;
      padding: 0.7em 2.7em;
      letter-spacing: 0.06em;
      position: relative;
      font-family: inherit;
      border-radius: 0.6em;
      overflow: hidden;
      transition: all 0.3s;
      line-height: 1.4em;
      border: 2px solid var(--green);
      background: linear-gradient(
        to right,
        rgba(27, 253, 156, 0.1) 1%,
        transparent 40%,
        transparent 60%,
        rgba(27, 253, 156, 0.1) 100%
      );
      color: var(--green);
      box-shadow:
        inset 0 0 10px rgba(27, 253, 156, 0.4),
        0 0 9px 3px rgba(27, 253, 156, 0.1);
      cursor: pointer;
    }

    button:hover {
      color: #82ffc9;
      box-shadow:
        inset 0 0 10px rgba(27, 253, 156, 0.6),
        0 0 9px 3px rgba(27, 253, 156, 0.2);
    }

    button::before {
      content: "";
      position: absolute;
      left: -4em;
      width: 4em;
      height: 100%;
      top: 0;
      transition: transform 0.4s ease-in-out;
      background: linear-gradient(
        to right,
        transparent 1%,
        rgba(27, 253, 156, 0.1) 40%,
        rgba(27, 253, 156, 0.1) 60%,
        transparent 100%
      );
      pointer-events: none;
    }

    button:hover::before { transform: translateX(15em); }

    .next-button {
      position: fixed;
      right: 28px;
      bottom: 28px;
      z-index: 1002;
      min-width: 150px;
      padding: 0.9em 2em;
      font-size: 17px;
    }

    .next-button::before { pointer-events: none; }

    #skin-screen {
      position: fixed;
      inset: 0;
      z-index: 1000;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      overflow: auto;
    }

    .skin-card {
      width: min(100%, 1100px);
      max-height: calc(100vh - 32px);
      overflow: auto;
      padding: 24px;
      border: 8px solid #000;
      border-radius: 8px;
      background: rgba(236, 236, 236, 0.97);
      box-shadow: 0 8px 30px rgba(0, 0, 0, 0.4);
      text-align: center;
      transform: scale(1.04);
    }

    .skin-card h1 {
      margin: 0 0 8px;
      color: #111;
      font-size: 28px;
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

    .player-select h2 {
      margin: 0 0 9px;
      font-size: 20px;
    }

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
        radial-gradient(circle at 65% 70%, rgba(0,120,180,.18) 0 12px, transparent 13px),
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

    .character-preview .arm-left {
      left: 25px;
      top: 38px;
      transform: rotate(55deg);
    }

    .character-preview .arm-right {
      right: 25px;
      top: 38px;
      transform: rotate(-55deg);
    }

    .character-preview .leg-left,
    .character-preview .leg-right {
      position: absolute;
      width: 12px;
      height: 70px;
      border-radius: 6px;
      background: var(--legs-color);
      z-index: 2;
    }

    .character-preview .leg-left {
      left: 28px;
      top: 106px;
      transform: rotate(55deg);
    }

    .character-preview .leg-right {
      right: 28px;
      top: 106px;
      transform: rotate(-55deg);
    }

    .wearable {
      display: none;
      position: absolute;
      pointer-events: none;
    }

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

    .hat-crown::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 100%;
      height: 4px;
      background: #a56a00;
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

    .hat-cap::before {
      content: "";
      position: absolute;
      width: 12px;
      height: 7px;
      left: 12px;
      top: 4px;
      border-radius: 50%;
      border-top: 2px solid rgba(255,255,255,.55);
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

    .moustache::before {
      left: 0;
      transform: rotate(18deg);
      clip-path: polygon(0 0, 100% 0, 75% 65%, 40% 100%, 10% 70%);
    }

    .moustache::after {
      right: 0;
      transform: rotate(-18deg);
      clip-path: polygon(0 0, 100% 0, 90% 70%, 60% 100%, 25% 65%);
    }

    /* A kézben tartott tárgyak közös csoportja. */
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

    .prop-cross {
      position: absolute;
      left: 17px;
      top: 4px;
      width: 8px;
      height: 34px;
      border: 1px solid #704512;
      border-radius: 2px;
      background: linear-gradient(90deg, #9b671e, #f2cf77, #9b671e);
    }

    .prop-cross::before {
      content: "";
      position: absolute;
      left: -8px;
      top: 8px;
      width: 23px;
      height: 8px;
      border: 1px solid #704512;
      border-radius: 2px;
      background: linear-gradient(#f4d77d, #b98224);
    }

    .prop-fishing {
      position: absolute;
      left: 18px;
      top: 1px;
      width: 3px;
      height: 43px;
      border-radius: 3px;
      background: linear-gradient(90deg, #57391a, #ddb668);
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
      transform: rotate(-8deg);
    }

    .prop-sword {
      position: absolute;
      left: 16px;
      top: -2px;
      width: 11px;
      height: 31px;
      background: linear-gradient(90deg, #8c9dac, #f5fbff 48%, #8799a8);
      border: 1px solid #546675;
      clip-path: polygon(25% 0, 75% 0, 100% 82%, 50% 100%, 0 82%);
      transform: rotate(-28deg);
      transform-origin: bottom;
    }

    .prop-sword::before {
      content: "";
      position: absolute;
      left: -3px;
      bottom: -6px;
      width: 15px;
      height: 4px;
      border-radius: 3px;
      background: #c39a50;
      border: 1px solid #75551e;
    }

    .prop-sword::after {
      content: "";
      position: absolute;
      left: 3px;
      bottom: -13px;
      width: 5px;
      height: 10px;
      background: repeating-linear-gradient(#4b2c17 0 3px, #b38a54 3px 5px);
      border: 1px solid #302014;
    }

    .prop-shield {
      position: absolute;
      left: 9px;
      top: 6px;
      width: 29px;
      height: 35px;
      border: 3px solid #c9a55b;
      border-radius: 8px 8px 13px 13px;
      background: linear-gradient(90deg, #184b79, #70b5cf 50%, #17446c);
      clip-path: polygon(0 0, 100% 0, 92% 65%, 50% 100%, 8% 65%);
    }

    .prop-shield::after {
      content: "";
      position: absolute;
      left: 11px;
      top: 4px;
      width: 3px;
      height: 22px;
      background: #e2c06d;
    }

    .prop-wand {
      position: absolute;
      left: 18px;
      top: 3px;
      width: 6px;
      height: 41px;
      border-radius: 4px;
      background: linear-gradient(90deg, #442078, #a56bd3, #55268b);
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
      box-shadow: 0 0 6px #dcaeff;
    }

    /* A cipők külön-külön, a két láb végére kerülnek. */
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
      box-shadow: inset 0 -3px #34251b;
    }

    .shoe.boot.left { left: 15px; transform: rotate(24deg); }
    .shoe.boot.right { right: 15px; transform: rotate(-24deg); }

    .shoe.boot::after {
      content: "";
      position: absolute;
      left: -2px;
      bottom: -3px;
      width: 22px;
      height: 3px;
      background: #34251b;
      border-radius: 2px;
    }

    .shoe.cleat {
      top: 166px;
      height: 10px;
      background: linear-gradient(#fafafa, #aaa);
      border: 1px solid #333;
      box-shadow: inset 0 -2px #555;
    }

    .shoe.cleat.left { left: 15px; transform: rotate(24deg); }
    .shoe.cleat.right { right: 15px; transform: rotate(-24deg); }

    .shoe.cleat::after {
      content: "";
      position: absolute;
      left: 3px;
      bottom: -4px;
      width: 2px;
      height: 4px;
      background: #222;
      box-shadow: 8px 0 #222;
    }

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

    .color-label {
      text-align: left;
      font-weight: bold;
      font-size: 12px;
    }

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

    .color-arrow::before,
    .accessory-arrow::before { display: none; }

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

    .accessory-label {
      text-align: left;
      font-size: 11px;
      font-weight: bold;
    }

    .accessory-arrow {
      width: 25px;
      height: 25px;
      font-size: 15px;
    }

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

    #gameCanvas {
      position: absolute;
      inset: 0;
      z-index: 3;
    }

    #scoreboard,
    #timer,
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
    #powerupNotice { top: 75px; font-size: 18px; font-weight: bold; }

    #message {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      color: white;
      font-size: 24px;
      line-height: 1.5;
      background: rgba(0, 0, 0, 0.85);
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
      background: rgba(0, 0, 0, 0.45);
      border: 1px solid rgba(255,255,255,.7);
      border-radius: 6px;
      cursor: pointer;
      font-size: 1.5rem;
      color: white;
      padding: 5px 8px;
      box-shadow: none;
      letter-spacing: 0;
    }

    .icon-button::before { display: none; }

    .icon-button:hover {
      color: #ffd700;
      background: rgba(0, 0, 0, 0.7);
      box-shadow: none;
    }

    #menuButton {
      font-size: 16px;
      font-weight: bold;
      padding: 9px 12px;
    }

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

    .touch-button::before { display: none; }
    .touch-button.up { grid-column: 2; grid-row: 1; }
    .touch-button.left { grid-column: 1; grid-row: 2; }
    .touch-button.down { grid-column: 2; grid-row: 2; }
    .touch-button.right { grid-column: 3; grid-row: 2; }

    @media (max-width: 800px) {
      #start-area { gap: 15px; flex-wrap: wrap; }
      .loader-wrapper { display: none; }
      .container { max-width: 100%; }
      .choice { width: 105px; padding: 11px 6px; font-size: 14px; }
      #startButton { font-size: 1.5rem; padding: 12px 24px; }
      #extra-icons { gap: 4px; }
      .icon-button { font-size: 1.2rem; padding: 5px; }
      #menuButton { font-size: 13px; padding: 8px; }
      #scoreboard, #timer { font-size: 14px; }
      #powerupNotice { top: 68px; font-size: 12px; max-width: 70%; }
      #message { width: calc(100% - 30px); font-size: 20px; }
      #touchControls { display: flex; }

      .touch-player {
        grid-template-columns: repeat(3, 34px);
        grid-template-rows: repeat(2, 34px);
      }

      .touch-button { font-size: 15px; }
      #skin-screen { padding: 7px; }

      .skin-card {
        width: 100%;
        max-height: calc(100vh - 14px);
        padding: 11px 7px;
        transform: none;
      }

      .skin-card h1 { font-size: 20px; }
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
        grid-template-columns: 39px 23px 1fr 23px;
        min-height: 27px;
        gap: 2px;
      }

      .color-label { font-size: 9px; }
      .color-arrow { width: 22px; height: 22px; font-size: 14px; }
      .color-swatch { height: 17px; }
      .skin-name { font-size: 8px; margin-top: 3px; }
      .accessory-selectors { gap: 2px; margin-top: 3px; }

      .accessory-row {
        grid-template-columns: 34px 21px 1fr 21px;
        min-height: 23px;
        gap: 2px;
      }

      .accessory-label,
      .accessory-name { font-size: 8px; }

      .accessory-arrow { width: 20px; height: 20px; font-size: 13px; }
      .control-hint { font-size: 9px; margin-top: 5px; padding: 4px; }
      .next-button { right: 9px; bottom: 9px; }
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

    <div class="container">
      <h1>SELECT GAME</h1>
      <div class="buttons">
        <div class="choice selected" id="onePlayerChoice">1-PLAYER</div>
        <div class="choice" id="twoPlayerChoice">2-PLAYER</div>
        <div class="choice" id="versusChoice">1v1</div>
      </div>
    </div>

    <button id="startButton">Start</button>
  </div>

  <section id="skin-screen" hidden>
    <div class="skin-card">
      <h1>Karakterválasztás</h1>
      <p class="skin-instructions">Válassz színeket és kiegészítőket!</p>
      <div class="character-select-layout" id="characterSelectLayout"></div>
    </div>
    <button id="continueButton" class="next-button">Tovább</button>
  </section>

  <canvas id="gameCanvas"></canvas>

  <div id="extra-icons">
    <button id="musicToggle" class="icon-button" title="Zene be/ki">🎵</button>
    <button id="pauseResume" class="icon-button" title="Szünet/Folytatás">⏸️</button>
    <button id="resetGame" class="icon-button" title="Újrakezdés">🔄</button>
    <button id="menuButton" class="icon-button" title="Vissza a menübe">Menu</button>
  </div>

  <div id="scoreboard">Pontszám: 0 | Célpont: 40</div>
  <div id="timer">Idő: 0:00:000</div>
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

    const targetScores = { single: 40, coop: 55, versus: 35 };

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

    const playerColorIndexes = [
      { head: 0, body: 0, legs: 0 },
      { head: 2, body: 2, legs: 2 }
    ];

    const playerAccessoryIndexes = [
      { head: 0, hand: 0, legs: 0 },
      { head: 0, hand: 0, legs: 0 }
    ];

    const players = [
      {
        x: 0, y: 0, size: 50, baseSpeed: 5, keys: {},
        sizeMultiplier: 1,
        colors: { head: "#666666", body: "#666666", legs: "#666666" },
        accessories: { head: null, hand: null, legs: null }
      },
      {
        x: 0, y: 0, size: 50, baseSpeed: 5, keys: {},
        sizeMultiplier: 1,
        colors: { head: "#e63946", body: "#e63946", legs: "#e63946" },
        accessories: { head: null, hand: null, legs: null }
      }
    ];

    const fishes = [];
    const rareFishes = [];
    const powerUps = [];
    const maxPowerUps = 5;
    const isMobile = () => window.matchMedia("(max-width: 800px)").matches;

    let score = 0;
    let playerScores = [0, 0];
    let gameStarted = false;
    let paused = false;
    let gameOver = false;
    let animationFrameId = null;
    let startTime = 0;
    let elapsedTimeMs = 0;
    let timerId = null;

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
              ${["head", "body", "legs"].map(part => `
                <div class="color-row">
                  <span class="color-label">${part === "head" ? "Fej" : part === "body" ? "Test" : "Láb"} színe</span>
                  <button class="color-arrow" data-player="${index}" data-part="${part}" data-step="-1">←</button>
                  <span class="color-swatch" id="swatch-${index}-${part}"></span>
                  <button class="color-arrow" data-player="${index}" data-part="${part}" data-step="1">→</button>
                </div>
              `).join("")}
            </div>
          </div>

          <div class="skin-name" id="skin-name-${index}"></div>
          <div class="accessory-selectors" data-accessory-player="${index}"></div>
          <div class="single-player-hint" id="single-player-hint">Irányítás: WASD</div>
          <div class="control-hint multiplayer-hint">
            ${index === 0 ? "WASD irányítja az 1. játékost" : "A nyilak irányítják a 2. játékost"}
          </div>
        </div>
      `;
    }

    document.getElementById("characterSelectLayout").innerHTML =
      characterMarkup(0) + characterMarkup(1);

    function getTargetScore() {
      return targetScores[gameMode];
    }

    function getPlayerScale() {
      return isMobile() ? 0.62 : 1;
    }

    function getPlayerSize(player) {
      return player.size * player.sizeMultiplier * getPlayerScale();
    }

    function resizeCanvas() {
      width = window.innerWidth;
      height = window.innerHeight;
      canvas.width = width;
      canvas.height = height;

      players[0].x = Math.min(players[0].x || width / 3, width - 25);
      players[0].y = Math.min(players[0].y || height / 2, height - 25);
      players[1].x = Math.min(players[1].x || (2 * width) / 3, width - 25);
      players[1].y = Math.min(players[1].y || height / 2, height - 25);
    }

    function updateMusicButton() {
      document.getElementById("musicToggle").textContent = musicEnabled ? "🎵" : "🔇";
    }

    function setMusicEnabled(enabled) {
      musicEnabled = enabled;
      updateMusicButton();
      if (musicEnabled && gameStarted) music.play().catch(() => {});
      else music.pause();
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
      const colorIndexes = playerColorIndexes[playerIndex];

      for (const part of ["head", "body", "legs"]) {
        preview.style.setProperty(
          `--${part}-color`,
          colorOptions[colorIndexes[part]].color
        );

        document.getElementById(`swatch-${playerIndex}-${part}`).style.backgroundColor =
          colorOptions[colorIndexes[part]].color;
      }

      document.getElementById(`skin-name-${playerIndex}`).textContent =
        `Fej: ${colorOptions[colorIndexes.head].name} | ` +
        `Test: ${colorOptions[colorIndexes.body].name} | ` +
        `Láb: ${colorOptions[colorIndexes.legs].name}`;

      const selected = {};

      for (const slot of Object.keys(accessoryOptions)) {
        const item = accessoryOptions[slot][playerAccessoryIndexes[playerIndex][slot]];
        selected[slot] = item.id;

        const nameEl = document.getElementById(`accessory-name-${playerIndex}-${slot}`);
        if (nameEl) nameEl.textContent = item.name;
      }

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

    function changePlayerColor(playerIndex, part, step) {
      const indexes = playerColorIndexes[playerIndex];
      indexes[part] = (indexes[part] + step + colorOptions.length) % colorOptions.length;
      updatePlayerSkinPreview(playerIndex);
    }

    function changeAccessory(playerIndex, slot, step) {
      const indexes = playerAccessoryIndexes[playerIndex];
      const options = accessoryOptions[slot];
      indexes[slot] = (indexes[slot] + step + options.length) % options.length;
      updatePlayerSkinPreview(playerIndex);
    }

    function applySelectedAppearance() {
      for (let i = 0; i < players.length; i++) {
        players[i].colors = {
          head: colorOptions[playerColorIndexes[i].head].color,
          body: colorOptions[playerColorIndexes[i].body].color,
          legs: colorOptions[playerColorIndexes[i].legs].color
        };

        players[i].accessories = {
          head: accessoryOptions.head[playerAccessoryIndexes[i].head].id,
          hand: accessoryOptions.hand[playerAccessoryIndexes[i].hand].id,
          legs: accessoryOptions.legs[playerAccessoryIndexes[i].legs].id
        };
      }
    }

    function initializePlayers() {
      players[0].x = width / 3;
      players[0].y = height / 2;
      players[1].x = (2 * width) / 3;
      players[1].y = height / 2;

      players.forEach(player => {
        player.keys = {};
        player.sizeMultiplier = 1;
      });

      applySelectedAppearance();

      sizeEffectTimeouts.forEach(timeout => clearTimeout(timeout));
      sizeEffectTimeouts[0] = null;
      sizeEffectTimeouts[1] = null;
    }

    function showPowerUpNotice(text) {
      const notice = document.getElementById("powerupNotice");
      notice.textContent = text;
      clearTimeout(powerUpNoticeTimeout);
      powerUpNoticeTimeout = setTimeout(() => notice.textContent = "", 2500);
    }

    function createBlueFish() {
      return {
        size: 40,
        x: Math.random() * Math.max(1, width - 40),
        y: Math.random() * Math.max(1, height - 40),
        baseSpeed: 1 + Math.random() * 2,
        direction: ["left", "right", "up", "down"][Math.floor(Math.random() * 4)],

        move() {
          if (performance.now() < fishFreezeUntil) return;
          const speed = this.baseSpeed * (performance.now() < fishSlowUntil ? 0.6 : 1);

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
          ctx.fillStyle = "#0099ff";
          ctx.beginPath();
          ctx.ellipse(this.x, this.y, this.size / 2, this.size / 4, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "#0066cc";
          ctx.beginPath();
          ctx.moveTo(this.x + this.size / 2, this.y);
          ctx.lineTo(this.x + this.size / 2 + 10, this.y - 5);
          ctx.lineTo(this.x + this.size / 2 + 10, this.y + 5);
          ctx.closePath();
          ctx.fill();
        }
      };
    }

    function createRareFish() {
      return {
        x: Math.random() * Math.max(1, width - 40),
        y: Math.random() * Math.max(1, height - 40),
        size: 40,
        visible: true,
        directionX: Math.random() < 0.5 ? -1 : 1,
        directionY: Math.random() < 0.5 ? -1 : 1,

        move() {
          if (!this.visible || performance.now() < fishFreezeUntil) return;

          const speed = 1.5 * (performance.now() < fishSlowUntil ? 0.6 : 1);
          this.x += this.directionX * speed;
          this.y += this.directionY * speed;

          if (this.x < this.size / 2 || this.x > width - this.size / 2) this.directionX *= -1;
          if (this.y < this.size / 2 || this.y > height - this.size / 2) this.directionY *= -1;

          this.x = Math.max(this.size / 2, Math.min(width - this.size / 2, this.x));
          this.y = Math.max(this.size / 2, Math.min(height - this.size / 2, this.y));
        },

        draw() {
          if (!this.visible) return;

          ctx.fillStyle = "yellow";
          ctx.beginPath();
          ctx.ellipse(this.x, this.y, this.size / 2, this.size / 2.4, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "orange";
          ctx.beginPath();
          ctx.arc(this.x - 10, this.y - 5, 4, 0, Math.PI * 2);
          ctx.arc(this.x + 10, this.y + 5, 4, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "black";
          ctx.beginPath();
          ctx.arc(this.x + this.size / 4, this.y - this.size / 8, 5, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "white";
          ctx.beginPath();
          ctx.arc(this.x + this.size / 4, this.y - this.size / 8, 2, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "yellow";
          ctx.beginPath();
          ctx.moveTo(this.x - this.size / 2, this.y);
          ctx.lineTo(this.x - this.size / 2 - 20, this.y - 10);
          ctx.lineTo(this.x - this.size / 2 - 20, this.y + 10);
          ctx.closePath();
          ctx.fill();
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
          ) this.visible = false;
        },

        draw() {
          if (!this.visible) return;

          ctx.save();
          ctx.shadowColor = "#ffd700";
          ctx.shadowBlur = 18;
          ctx.fillStyle = "#ffd700";

          ctx.beginPath();
          ctx.ellipse(this.x, this.y, this.size / 2, this.size / 3, 0, 0, Math.PI * 2);
          ctx.fill();

          ctx.beginPath();
          ctx.moveTo(this.x + this.size / 2, this.y);
          ctx.lineTo(this.x + this.size / 2 + 12, this.y - 8);
          ctx.lineTo(this.x + this.size / 2 + 12, this.y + 8);
          ctx.closePath();
          ctx.fill();

          ctx.fillStyle = "#111";
          ctx.beginPath();
          ctx.arc(this.x - 7, this.y - 3, 2, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }
      };
    }

    for (let i = 0; i < 12; i++) fishes.push(createBlueFish());

    function resetRareFishes() {
      rareFishes.length = 0;
      for (let i = 0; i < 12; i++) rareFishes.push(createRareFish());
    }

    function updateTimerDisplay() {
      const totalMs = Math.floor(elapsedTimeMs);
      const minutes = Math.floor(totalMs / 60000);
      const seconds = Math.floor((totalMs % 60000) / 1000);
      const milliseconds = totalMs % 1000;

      document.getElementById("timer").textContent =
        `Idő: ${minutes}:${String(seconds).padStart(2, "0")}:${String(milliseconds).padStart(3, "0")}`;
    }

    function startTimer() {
      stopTimer();
      startTime = performance.now() - elapsedTimeMs;

      timerId = setInterval(() => {
        if (!paused && gameStarted && !gameOver) {
          elapsedTimeMs = performance.now() - startTime;
          updateTimerDisplay();
        }
      }, 10);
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
          `1. játékos: ${playerScores[0]} | 2. játékos: ${playerScores[1]} | Cél: ${getTargetScore()}`;
      } else {
        scoreboard.textContent = `Pontszám: ${score} | Célpont: ${getTargetScore()}`;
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

    function movePlayers() {
      if (!gameStarted || paused || gameOver) return;

      const now = performance.now();

      for (const player of getActivePlayers()) {
        const index = player === players[0] ? 0 : 1;
        if (now < freezeUntil[index]) continue;

        const slowMultiplier = now < slowUntil[index] ? 0.5 : 1;
        const speedMultiplier = now < speedUntil[index] ? 1.4 : 1;
        const speed = player.baseSpeed * slowMultiplier * speedMultiplier;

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

        const effectiveSize = getPlayerSize(player);
        player.x = Math.max(effectiveSize / 2, Math.min(width - effectiveSize / 2, player.x));
        player.y = Math.max(effectiveSize / 2, Math.min(height - effectiveSize / 2, player.y));
      }
    }

    function drawHeadAccessory(player, x, headY, scale) {
      const accessory = player.accessories.head;
      ctx.save();
      ctx.lineJoin = "round";

      if (accessory === "crown") {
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
      } else if (accessory === "cap") {
        ctx.fillStyle = "#c52b2b";
        ctx.strokeStyle = "#651616";
        ctx.lineWidth = 1.5 * scale;

        ctx.beginPath();
        ctx.arc(x, headY - 5 * scale, 11 * scale, Math.PI, Math.PI * 2);
        ctx.lineTo(x + 12 * scale, headY - 2 * scale);
        ctx.lineTo(x - 12 * scale, headY - 2 * scale);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.ellipse(x + 8 * scale, headY - 2 * scale, 8 * scale, 2.5 * scale, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();
      } else if (accessory === "moustache") {
        ctx.fillStyle = "#342018";
        ctx.beginPath();
        ctx.moveTo(x, headY + 2 * scale);
        ctx.bezierCurveTo(
          x - 4 * scale, headY - 1 * scale,
          x - 7 * scale, headY - 3 * scale,
          x - 11 * scale, headY
        );
        ctx.bezierCurveTo(
          x - 10 * scale, headY + 7 * scale,
          x - 4 * scale, headY + 7 * scale,
          x, headY + 4 * scale
        );
        ctx.bezierCurveTo(
          x + 4 * scale, headY + 7 * scale,
          x + 10 * scale, headY + 7 * scale,
          x + 11 * scale, headY
        );
        ctx.bezierCurveTo(
          x + 7 * scale, headY - 3 * scale,
          x + 4 * scale, headY - 1 * scale,
          x, headY + 2 * scale
        );
        ctx.fill();
      }

      ctx.restore();
    }

    function drawHandProp(player, handX, handY, scale) {
      const item = player.accessories.hand;
      if (!item) return;

      ctx.save();
      ctx.lineCap = "round";
      ctx.lineJoin = "round";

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
        ctx.lineTo(handX + 4 * scale, handY - 29 * scale);
        ctx.stroke();

        ctx.strokeStyle = "#333";
        ctx.lineWidth = 1 * scale;
        ctx.beginPath();
        ctx.moveTo(handX + 4 * scale, handY - 29 * scale);
        ctx.lineTo(handX + 12 * scale, handY - 12 * scale);
        ctx.stroke();
      } else if (item === "sword") {
        ctx.save();
        ctx.translate(handX, handY);
        ctx.rotate(-0.45);

        ctx.fillStyle = "#533618";
        ctx.fillRect(-2.5 * scale, -1 * scale, 5 * scale, 14 * scale);

        ctx.fillStyle = "#d2ad62";
        ctx.fillRect(-8 * scale, -2 * scale, 16 * scale, 4 * scale);

        ctx.fillStyle = "#cbd7df";
        ctx.strokeStyle = "#56636d";
        ctx.lineWidth = 1 * scale;
        ctx.beginPath();
        ctx.moveTo(-3 * scale, -2 * scale);
        ctx.lineTo(-4 * scale, -25 * scale);
        ctx.lineTo(0, -34 * scale);
        ctx.lineTo(4 * scale, -25 * scale);
        ctx.lineTo(3 * scale, -2 * scale);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
        ctx.restore();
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
        ctx.shadowColor = "#d887ff";
        ctx.shadowBlur = 8 * scale;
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
      ctx.lineJoin = "round";

      // A két cipő közvetlenül a bal és jobb láb végpontjára kerül.
      const feet = [
        { x: x - 10 * scale, angle: 35 },
        { x: x + 10 * scale, angle: -35 }
      ];

      for (const foot of feet) {
        ctx.save();
        ctx.translate(foot.x, footY);
        ctx.rotate(foot.angle * Math.PI / 180);

        if (type === "boots") {
          ctx.fillStyle = "#74461f";
          ctx.strokeStyle = "#3d2818";
          ctx.lineWidth = 1.5 * scale;

          ctx.beginPath();
          ctx.roundRect(-4 * scale, -7 * scale, 15 * scale, 10 * scale, 2 * scale);
          ctx.fill();
          ctx.stroke();

          ctx.fillStyle = "#39291c";
          ctx.fillRect(-5 * scale, 1 * scale, 17 * scale, 3 * scale);

          ctx.strokeStyle = "#e0bd82";
          ctx.lineWidth = 0.8 * scale;
          ctx.beginPath();
          ctx.moveTo(0, -5 * scale);
          ctx.lineTo(5 * scale, -5 * scale);
          ctx.moveTo(0, -2 * scale);
          ctx.lineTo(5 * scale, -2 * scale);
          ctx.stroke();
        }

        if (type === "cleats") {
          ctx.fillStyle = "#e7e9e9";
          ctx.strokeStyle = "#333";
          ctx.lineWidth = 1.2 * scale;

          ctx.beginPath();
          ctx.roundRect(-4 * scale, -5 * scale, 15 * scale, 8 * scale, 2 * scale);
          ctx.fill();
          ctx.stroke();

          ctx.fillStyle = "#333";
          ctx.fillRect(-2 * scale, 2 * scale, 2 * scale, 4 * scale);
          ctx.fillRect(4 * scale, 2 * scale, 2 * scale, 4 * scale);
          ctx.fillRect(9 * scale, 2 * scale, 2 * scale, 4 * scale);
        }

        ctx.restore();
      }

      ctx.restore();
    }

    function drawPlayer(player, index) {
      const scale = player.sizeMultiplier * getPlayerScale();
      const size = player.size * scale;
      const x = player.x;
      const headY = player.y - size / 4;
      const torsoTop = headY + 10 * scale;
      const torsoBottom = player.y + size / 4;
      const footY = player.y + size / 2;
      const now = performance.now();

      if (now < shieldUntil[index]) {
        ctx.save();
        ctx.strokeStyle = "#6ff";
        ctx.lineWidth = 4 * getPlayerScale();
        ctx.shadowColor = "#6ff";
        ctx.shadowBlur = 15;
        ctx.beginPath();
        ctx.arc(x, player.y, size * 0.8, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
      }

      if (now < magnetUntil[index]) {
        ctx.save();
        ctx.strokeStyle = "rgba(255,80,255,.6)";
        ctx.lineWidth = 2 * getPlayerScale();
        ctx.beginPath();
        ctx.arc(x, player.y, size * 1.5, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
      }

      // Lábak.
      ctx.lineWidth = 3 * getPlayerScale();
      ctx.strokeStyle = player.colors.legs;
      ctx.beginPath();
      ctx.moveTo(x, torsoBottom);
      ctx.lineTo(x - 10 * scale, footY);
      ctx.moveTo(x, torsoBottom);
      ctx.lineTo(x + 10 * scale, footY);
      ctx.stroke();

      // Cipők a lábak végpontjain.
      drawShoes(player, x, footY, scale);

      // Fej.
      ctx.strokeStyle = player.colors.head;
      ctx.beginPath();
      ctx.arc(x, headY, 10 * scale, 0, Math.PI * 2);
      ctx.stroke();

      // Törzs és karok.
      ctx.strokeStyle = player.colors.body;
      ctx.beginPath();
      ctx.moveTo(x, torsoTop);
      ctx.lineTo(x, torsoBottom);
      ctx.moveTo(x, player.y);
      ctx.lineTo(x - 10 * scale, player.y - 10 * scale);
      ctx.moveTo(x, player.y);
      ctx.lineTo(x + 10 * scale, player.y - 10 * scale);
      ctx.stroke();

      // A tárgy a jobb kéz végpontjánál rajzolódik ki, a kar fölötti rétegben.
      const handX = x + 10 * scale;
      const handY = player.y - 10 * scale;

      drawHeadAccessory(player, x, headY, scale);
      drawHandProp(player, handX, handY, scale);

      ctx.fillStyle = player.colors.body;
      ctx.beginPath();
      ctx.arc(handX, handY, 2.2 * scale, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawPlayers() {
      drawPlayer(players[0], 0);
      if (gameMode !== "single") drawPlayer(players[1], 1);
    }

    const powerUpTypes = [
      { name: "Gem stone", emoji: "💎", weight: 1 / 3 },
      { name: "Snowflake", emoji: "❄️", weight: 1 / 7 },
      { name: "Snail", emoji: "🐌", weight: 1 / 3 },
      { name: "Lightning mood", emoji: "⚡", weight: 1 / 4 },
      { name: "Magnet", emoji: "🧲", weight: 1 / 7 },
      { name: "Elephant", emoji: "🐘", weight: 1 / 3, versusOnly: true },
      { name: "Mouse", emoji: "🐭", weight: 1 / 3, versusOnly: true },
      { name: "Beer mugs", emoji: "🍻", weight: 1 / 3, versusOnly: true },
      { name: "Shield", emoji: "🛡️", weight: 1 / 9, versusOnly: true }
    ];

    function choosePowerUp() {
      const available = powerUpTypes.filter(item =>
        !item.versusOnly || gameMode === "versus"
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
        expiresAt: performance.now() + 4000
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

      switch (powerUp.name) {
        case "Gem stone":
          addPoint(playerIndex, 5);
          showPowerUpNotice(`💎 ${playerName} +5 pontot kapott!`);
          break;
        case "Snowflake":
          if (gameMode === "versus") {
            freezeUntil[opponentIndex] = Math.max(freezeUntil[opponentIndex], now) + 3000;
            fishFreezeUntil = Math.max(fishFreezeUntil, now) + 3000;
            showPowerUpNotice(`❄️ ${playerName} lefagyasztotta az ellenfelet és a halakat!`);
          } else {
            fishFreezeUntil = Math.max(fishFreezeUntil, now) + 3000;
            showPowerUpNotice("❄️ A halak 3 másodpercre megfagytak!");
          }
          break;
        case "Snail":
          if (gameMode === "versus") {
            slowUntil[opponentIndex] = Math.max(slowUntil[opponentIndex], now) + 5000;
            showPowerUpNotice(`🐌 ${playerName} lelassította az ellenfelét!`);
          } else {
            fishSlowUntil = Math.max(fishSlowUntil, now) + 5000;
            showPowerUpNotice("🐌 A halak 5 másodpercig lassabban úsznak!");
          }
          break;
        case "Lightning mood":
          speedUntil[playerIndex] = Math.max(speedUntil[playerIndex], now) + 4000;
          showPowerUpNotice(`⚡ ${playerName} 4 másodpercig gyorsabb!`);
          break;
        case "Magnet":
          magnetUntil[playerIndex] = Math.max(magnetUntil[playerIndex], now) + 6000;
          showPowerUpNotice(`🧲 ${playerName} 6 másodpercre mágnest kapott!`);
          break;
        case "Elephant":
          applySizeEffect(playerIndex, 1.7, 4000);
          showPowerUpNotice(`🐘 ${playerName} 4 másodpercre nagyobb lett!`);
          break;
        case "Mouse":
          applySizeEffect(opponentIndex, 0.5, 4000);
          showPowerUpNotice("🐭 Az ellenfél 4 másodpercre kisebb lett!");
          break;
        case "Beer mugs":
          controlsReversedUntil[opponentIndex] =
            Math.max(controlsReversedUntil[opponentIndex], now) + 3500;
          showPowerUpNotice(`🍻 ${playerName} megfordította az ellenfél irányítását!`);
          break;
        case "Shield":
          if (gameMode === "versus") {
            shieldUntil[opponentIndex] =
              Math.max(shieldUntil[opponentIndex], now) + 5000;
            showPowerUpNotice(`🛡️ ${playerName} pajzsa 5 másodpercig védi az ellenfelet!`);
          }
          break;
      }
    }

    function endGame() {
      if (gameOver) return;

      gameOver = true;
      stopTimer();
      clearTimeout(powerUpSpawnTimeout);
      clearTimeout(goldenFishTimeout);
      powerUps.length = 0;

      if (gameMode === "versus") {
        let result = "Döntetlen! 🤝";
        if (playerScores[0] > playerScores[1]) result = "Az 1. játékos nyert! 🏆";
        else if (playerScores[1] > playerScores[0]) result = "A 2. játékos nyert! 🏆";

        showMessage(
          `${result}<br><br>1. játékos: ${playerScores[0]} pont<br>` +
          `2. játékos: ${playerScores[1]} pont`
        );
      } else {
        showMessage("Gratulálok! Nyertél!");
      }
    }

    function addPoint(playerIndex, points) {
      if (gameOver) return;

      if (gameMode === "versus") {
        playerScores[playerIndex] += points;
        if (playerScores[playerIndex] >= getTargetScore()) endGame();
      } else {
        score += points;
        if (score >= getTargetScore()) endGame();
      }

      updateScoreboard();
    }

    function moveFishTowardPlayer(fish, player, amount) {
      const dx = player.x - fish.x;
      const dy = player.y - fish.y;
      const distance = Math.hypot(dx, dy) || 1;
      fish.x += (dx / distance) * amount;
      fish.y += (dy / distance) * amount;
    }

    function checkCollision() {
      const now = performance.now();

      for (const fish of fishes) {
        for (const player of getActivePlayers()) {
          const playerIndex = player === players[0] ? 0 : 1;
          const distance = Math.hypot(fish.x - player.x, fish.y - player.y);

          if (now < magnetUntil[playerIndex] && distance < 180) {
            moveFishTowardPlayer(fish, player, 2.5);
          }

          if (
            distance < fish.size / 2 + getPlayerSize(player) / 2 &&
            now >= shieldUntil[playerIndex]
          ) {
            fish.x = Math.random() * Math.max(1, width - fish.size);
            fish.y = Math.random() * Math.max(1, height - fish.size);
            addPoint(playerIndex, 1);
            break;
          }
        }
      }

      for (const fish of rareFishes) {
        if (!fish.visible) continue;

        for (const player of getActivePlayers()) {
          const playerIndex = player === players[0] ? 0 : 1;
          const distance = Math.hypot(fish.x - player.x, fish.y - player.y);

          if (
            distance < fish.size / 2 + getPlayerSize(player) / 2 &&
            now >= shieldUntil[playerIndex]
          ) {
            fish.visible = false;
            addPoint(playerIndex, 2);
            break;
          }
        }
      }

      if (goldenFish && goldenFish.visible) {
        for (const player of getActivePlayers()) {
          const playerIndex = player === players[0] ? 0 : 1;
          const distance = Math.hypot(goldenFish.x - player.x, goldenFish.y - player.y);

          if (
            distance < goldenFish.size / 2 + getPlayerSize(player) / 2 &&
            now >= shieldUntil[playerIndex]
          ) {
            goldenFish.visible = false;
            addPoint(playerIndex, 10);
            showPowerUpNotice("🌟 Aranyhal! +10 pont");
            break;
          }
        }
      }

      for (let i = powerUps.length - 1; i >= 0; i--) {
        const powerUp = powerUps[i];

        for (const player of getActivePlayers()) {
          const playerIndex = player === players[0] ? 0 : 1;
          const distance = Math.hypot(powerUp.x - player.x, powerUp.y - player.y);

          if (distance < powerUp.size / 2 + getPlayerSize(player) / 2) {
            powerUps.splice(i, 1);
            activatePowerUp(powerUp, playerIndex);
            break;
          }
        }
      }
    }

    function scheduleGoldenFish() {
      clearTimeout(goldenFishTimeout);
      if (!gameStarted || paused || gameOver) return;

      goldenFishTimeout = setTimeout(() => {
        if (gameStarted && !paused && !gameOver) {
          goldenFish = createGoldenFish();
          showPowerUpNotice("🌟 Gyors aranyhal jelent meg! Kapd el!");
        }
        scheduleGoldenFish();
      }, 12000 + Math.random() * 8000);
    }

    function gameLoop() {
      if (!gameStarted || paused || gameOver) return;

      ctx.clearRect(0, 0, width, height);
      ctx.fillStyle = "rgba(0, 31, 63, 0.18)";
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
      drawPlayers();
      checkCollision();

      if (!gameOver) animationFrameId = requestAnimationFrame(gameLoop);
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

      clearTimeout(powerUpSpawnTimeout);
      clearTimeout(goldenFishTimeout);

      sizeEffectTimeouts.forEach(timeout => clearTimeout(timeout));
      sizeEffectTimeouts[0] = null;
      sizeEffectTimeouts[1] = null;

      players.forEach(player => player.sizeMultiplier = 1);
      document.getElementById("powerupNotice").textContent = "";
    }

    function resetGame() {
      if (animationFrameId !== null) cancelAnimationFrame(animationFrameId);
      animationFrameId = null;

      clearPowerUpEffects();
      score = 0;
      playerScores = [0, 0];
      gameOver = false;
      paused = false;
      goldenFish = null;

      updateScoreboard();
      showMessage("");
      resetTimer();
      initializePlayers();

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

    function returnToMenu() {
      if (animationFrameId !== null) cancelAnimationFrame(animationFrameId);
      animationFrameId = null;

      stopTimer();
      clearPowerUpEffects();

      gameStarted = false;
      paused = false;
      gameOver = false;
      score = 0;
      playerScores = [0, 0];
      goldenFish = null;

      updateScoreboard();
      resetTimer();
      showMessage("");
      initializePlayers();
      resetRareFishes();
      ctx.clearRect(0, 0, width, height);

      document.getElementById("skin-screen").hidden = true;
      document.getElementById("start-area").style.display = "flex";
      document.getElementById("pauseResume").textContent = "⏸️";

      if (!musicEnabled) music.pause();
    }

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

    function showSkinScreen() {
      const multiplayer = gameMode !== "single";

      document.getElementById("start-area").style.display = "none";
      document.getElementById("skin-screen").hidden = false;
      document.getElementById("player-select-1").hidden = !multiplayer;

      document.querySelectorAll(".multiplayer-hint").forEach(hint => {
        hint.hidden = !multiplayer;
      });

      document.getElementById("single-player-hint").style.display =
        multiplayer ? "none" : "block";

      updatePlayerSkinPreview(0);
      updatePlayerSkinPreview(1);
    }

    function startGameplay() {
      if (gameStarted) return;

      gameStarted = true;
      gameOver = false;
      paused = false;
      score = 0;
      playerScores = [0, 0];
      goldenFish = null;

      clearPowerUpEffects();
      updateScoreboard();
      showMessage("");
      initializePlayers();

      document.getElementById("skin-screen").hidden = true;

      if (musicEnabled) music.play().catch(() => {});
      else music.pause();

      gameLoop();
      startTimer();
      schedulePowerUp();
      scheduleGoldenFish();
    }

    document.getElementById("onePlayerChoice")
      .addEventListener("click", () => selectMode("single"));

    document.getElementById("twoPlayerChoice")
      .addEventListener("click", () => selectMode("coop"));

    document.getElementById("versusChoice")
      .addEventListener("click", () => selectMode("versus"));

    document.getElementById("startButton").addEventListener("click", () => {
      if (!gameStarted) showSkinScreen();
    });

    document.getElementById("continueButton")
      .addEventListener("click", startGameplay);

    document.querySelectorAll(".color-arrow").forEach(button => {
      button.addEventListener("click", () => {
        changePlayerColor(
          Number(button.dataset.player),
          button.dataset.part,
          Number(button.dataset.step)
        );
      });
    });

    document.addEventListener("keydown", event => {
      const skinScreen = document.getElementById("skin-screen");

      if (!skinScreen.hidden) {
        const key = event.key.toLowerCase();

        if (event.key === "ArrowLeft") {
          event.preventDefault();
          changePlayerColor(0, "head", -1);
        } else if (event.key === "ArrowRight") {
          event.preventDefault();
          changePlayerColor(0, "head", 1);
        } else if (event.key === "ArrowUp") {
          event.preventDefault();
          changePlayerColor(0, "body", 1);
        } else if (event.key === "ArrowDown") {
          event.preventDefault();
          changePlayerColor(0, "body", -1);
        } else if (key === "a" && gameMode !== "single") {
          changePlayerColor(1, "head", -1);
        } else if (key === "d" && gameMode !== "single") {
          changePlayerColor(1, "head", 1);
        } else if (key === "w" && gameMode !== "single") {
          changePlayerColor(1, "body", 1);
        } else if (key === "s" && gameMode !== "single") {
          changePlayerColor(1, "body", -1);
        } else if (event.key === "Enter") {
          startGameplay();
        }
        return;
      }

      const key = event.key;

      if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", " "].includes(key)) {
        event.preventDefault();
      }

      if (["w", "a", "s", "d", "W", "A", "S", "D"].includes(key)) {
        players[0].keys[key.toLowerCase()] = true;
      }

      if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight"].includes(key)) {
        players[1].keys[key] = true;
      }
    });

    document.addEventListener("keyup", event => {
      const key = event.key;

      if (["w", "a", "s", "d", "W", "A", "S", "D"].includes(key)) {
        players[0].keys[key.toLowerCase()] = false;
      }

      if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight"].includes(key)) {
        players[1].keys[key] = false;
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
      setMusicEnabled(!musicEnabled);
    });

    document.getElementById("pauseResume").addEventListener("click", () => {
      if (!gameStarted || gameOver) return;

      paused = !paused;

      if (paused) {
        document.getElementById("pauseResume").textContent = "▶️";
        stopTimer();
        clearTimeout(powerUpSpawnTimeout);
        clearTimeout(goldenFishTimeout);
      } else {
        document.getElementById("pauseResume").textContent = "⏸️";
        startTimer();
        gameLoop();
        schedulePowerUp();
        scheduleGoldenFish();
      }
    });

    document.getElementById("resetGame").addEventListener("click", () => {
      if (gameStarted) resetGame();
    });

    document.getElementById("menuButton").addEventListener("click", returnToMenu);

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
    resizeCanvas();
    resetRareFishes();
    updateScoreboard();
    updateTimerDisplay();
    updateMusicButton();
    updatePlayerSkinPreview(0);
    updatePlayerSkinPreview(1);
  </script>
</body>
</html>
