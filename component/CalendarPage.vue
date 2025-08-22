<script setup>
import { ref, computed } from "vue";

// Get current date
const date = new Date();
const day = String(date.getDate()).padStart(2, "0");
const month = date.getMonth() + 1; // month is 0-indexed
const monthStr = String(month).padStart(2, "0");
const year = date.getFullYear(); // Already declared here — don't redeclare below
const yearStr = String(year); // Use this for "yy" format

// Final formatted date: dd-mm-yy
const formattedDate = `${yearStr}-${monthStr}-${day}`;

// Optional month name for display
const m = ref([
  "January",
  "February",
  "March",
  "April",
  "May",
  "June",
  "July",
  "August",
  "September",
  "October",
  "November",
  "December",
]);

const monthName = computed(() => m.value[month - 1]);
</script>

<template>
  <section :class="attr['container']">
    <div :class="attr['row']">
      <div :class="attr['col']">
        <div :class="attr['header']">
          <div id="btn-back" :class="attr['btn']">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="24"
              height="24"
              viewBox="0 0 24 24"
            >
              <path
                fill="none"
                stroke="currentColor"
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="m14 7l-5 5m0 0l5 5"
              />
            </svg>
          </div>
          <div id="month">
            <p>{{ monthName }} {{ year }}</p>
          </div>
          <div id="btn-front" :class="attr['btn']">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="24"
              height="24"
              viewBox="0 0 24 24"
            >
              <path
                fill="none"
                stroke="currentColor"
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="m14 7l-5 5m0 0l5 5"
                transform="rotate(180 12 12)"
              />
              <!-- Add this line to rotate the SVG -->
            </svg>
          </div>
        </div>
        <section :class="attr['form-holder']">
          <form :class="attr['form']">
            <div :class="attr['event-holder']">
              <label for="event">Event</label>
              <!-- prettier-ignore -->
              <br >
              <!-- prettier-ignore -->
              <br >
              <!--prettier-ignore-->
              <input
                id="event"
                type="text"
                name="event"
                placeholder=" Enter event"
              >
            </div>

            <div :class="attr['dates']">
              <div>
                <label for="from"> From</label>
                <!-- prettier-ignore -->
                <br >
                <!-- prettier-ignore -->
                <br >
                <!-- prettier-ignore -->
                <input id="from" type="text"  name="from"  :readonly="true" :value=" formattedDate " >
              </div>
              <div>
                <label for="to">To</label>
                <!-- prettier-ignore -->
                <br >
                <!-- prettier-ignore -->
                <br >
                <!-- prettier-ignore -->
                <input id="to" type="text"  name="to"  >
              </div>
            </div>
            <div :class="attr['b-s-h']">
              <button :class="attr['add']">ADD</button>
              <button :class="attr['edit']">OVERRIDE</button>
            </div>
          </form>
        </section>
      </div>
      <div :class="attr['col']">
        <div :class="attr['h-2']">
          <button :class="attr['r']">THIS MONTH</button>
        </div>
        <div :class="attr['c-h']">
          <table>
            <thead>
              <tr>
                <th>SUN</th>
                <th>MON</th>
                <th>TUE</th>
                <th>WED</th>
                <th>THU</th>
                <th>FRI</th>
                <th>SAT</th>
              </tr>
            </thead>
          </table>
        </div>
      </div>
    </div>
  </section>
</template>

<style lang="stylus" module="attr">

$--theme_primary = #02afa0
$--theme-secondary = #1e9188
$--theme_grey = #ebebeb

.container
    width 90%
    margin auto auto
    outline 1px solid $--theme-secondary
    border-radius 20px
    background-color $--theme_primary

    .row
        display flex
        flex-direction column
        justify-content space-between

        .col
            width 100%
            .header
              display flex
              flex-direction row
              align-items center
              justify-content space-between
              padding 10px
              color white
              font-weight bold
              font-size 1.25rem
              .btn
                background-color white
                color $--theme_primary
                border none
                cursor pointer
                padding 10px
                height fit-content
                padding 0
                border-radius 50%

            .form-holder
              background-color white
              padding  20px

              form
                display flex
                flex-direction column
                gap 10px
                box-sizing border-box

                input
                  box-sizing border-box
                  padding 10px 15px
                  width 100%


              .event-holder, .dates
                width 100%

              .dates
                display flex
                gap 10px
                flex-direction column
                width 100%
                div
                  width 100%
              .b-s-h
                display flex
                flex-direction row
                justify-content center
                gap 20px
                outline 1px solid red


            .h-2
              padding 10px
              display flex
              align-items center
              .r
                width 100%
                outline 1px solid white
                background-color $--theme_primary
                border none
                color white
                padding 10px
            .c-h
              padding 10px
              table
                width 100%
                thead
                  tr
                    th
                      color white




  @media (min-width: 1280px)
    .conta iner
      max-width 80%
      position absolute
      left 50%
      top 50%
      transform translate(-50%,-50%)

      .row
        flex-direction row

        .col
          .form-holder
            form
              .dates
               flex-direction row
               justify-content space-between
</style>
