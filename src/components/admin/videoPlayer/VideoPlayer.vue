
<template>
    <video
      :src="src"
      :muted="muted"
      :autoplay="autoplay"
      :loop="loop",
      :width="width"
      :height="height"
      :poster="poster"
      :preload="preload"
      :playsinline="true"
      ref="player"
      class="w-full h-full object-contain"
    />

    <slot
      name="controls"
      *:play="play"
      :pause="pause"
      :playing="playing"
      :toggle-play="togglePlay"
      :video-muted="videoMuted"
      :toggle-mute="toggleMute"
    >
    </slot>


</template>



<script>


const EVENTS = [
    "play",
    "pause",
    "ended",
    "loadeddata",
    "waiting",
    "playing",
    "timeupdate",
    "canplay",
    "canplaythrough",
    "statechanged"
    ]


export default{
    
 name:"VideoPlayer",

 props:{
   src:{type:String, required:true},
   controls:{type:Boolean, required:false, default:false},
   loop:{type:Boolean, required:false, default:false},
   width:{type:Number, required:false, default:500},
   height:{type:Number, required:false, default:281},
   autoplay:{type:Boolean, required:false, default:false},
   muted:{type:Boolean, required:false, default:false},
   poster:{type:String, required:false},
   preload:{type:String, required:false, default:"auto"},
 },



 data(){
    return{
        playing:false,
        videoMuted:false,
        currentTime:0,
    };
 },

 mounted(){
  const player = this.$refs.player;

  this.bindEvents();
  this.currentTime = player.currentTime
 },

methods:{
  bindEvents(){
    EVENTS.forEach((event) =>{
      this.bindVideoEvent(event);
    });
  },
  bindVideoEvent(which){
    const player = this.$refs.player;

    player.addEventListener(
      which,
      (event) => {
        this.$emit(which, {event, player:this})
      }
    );
  },
  play(){
    this.$refs.player.play();
    this.setPlaying(true)
  },

  pause(){
    this.$refs.player.pause();
    this.setPlaying(false)
  },

  setPlaying(state){
    this.playing = state;
  },

  togglePlay(){
    if(this.playing){
        this.pause();
    }else{
        this.play();
    }
  },

  setCurrentTime(seconds){
    this.$refs.player.currentTime = seconds
  },
  mute(){
    this.$refs.player.muted = true;
    this.setMuted(true);
  },

  unmute(){
    this.$refs.player.muted = false;
    this.setMuted(false);
  },

  setMuted(state){
    this.videoMuted = state;
  },

  toggleMute(){
    if(this.videoMuted){
      this.unmute();
    }else{
        this.mute();
    }

  }



}

}

</script>