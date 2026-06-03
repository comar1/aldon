<template>
    <div class="flex flex-row justify-center bg-[#fcfbf7] p-[1rem] font-serif text-l">
        <div class="">Aldon</div>
        <div class="">
            <ul class="flex flex-row mx-[15rem] gap-[2rem]">
                <li href="#">Home</li>
                <li href="#">Our Story</li>
                <li href="#">The Details</li>
                <li href="#">Wedding Party</li>
                <li href="#">Travel Guide</li>
                <li href="#">FAQs</li>
                <li href="#">Registry</li>
            </ul>
        </div>
    </div>
</template>

<style>
li {
  position: relative;
  cursor: pointer;
}

/* underline */
li::after {
  content: "";
  position: absolute;
  left: 50%;
  bottom: -4px;
  width: 100%;
  height: 1px;
  background: black;

  transform: translateX(-50%) scaleX(0);
  transform-origin: center;

  opacity: 0;
  transition: all 0.3s ease;
}

li:hover::after {
  transform: translateX(-50%) scaleX(1);
  opacity: 1;
}

</style>