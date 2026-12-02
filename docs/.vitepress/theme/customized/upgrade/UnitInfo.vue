<script setup>
import { ref, onMounted } from "vue";
import { getFileExtension, replaceFileExtension, getConvertWebpInfo } from "@/assets/global/utils.js";

const props = defineProps({
    folder: {
        type: String,
        required: true
    },
    imgSrc: {
        type: String,
        required: true
    },
    imgAlt: {
        type: String,
        default: ""
    },
    description: {
        type: String,
        default: null
    },
    isSmallImg: {
        type: Boolean,
        default: false
    }
});

const isAbsolute = props.imgSrc.startsWith("http://") || props.imgSrc.startsWith("https://") || props.imgSrc.startsWith("/");
const linkPrefix = isAbsolute ? "" : "https://static.clashpost.com/upgrade/" + props.folder + "/";
const imgSrcOriginal = props.imgSrc;
const imgExtension = getFileExtension(imgSrcOriginal);
const hasAdditionalSource = !isAbsolute && getConvertWebpInfo(imgExtension);

const localOriginal = "/images/upgrade/" + props.folder + "/" + props.imgSrc;
const localWebp = replaceFileExtension(localOriginal, ".webp");
const isKnownLocal = [
    "008c", "010a", "0604", "0842", "0747", "0726", "07e5", "0906", "0907", "0908",
    "1287", "1288", "2500", "0e1c", "0e1d", "0e1e", "0e1f", "0e20", "031a", "031b", "048b", "048c", "048d",
    "X-Bow13", "X-Bow14", "Scattershot7", "Builders_Hut8", "Builders_Hut9", "Monolith5", "Army_Camp14",
    "Dark_Barracks13", "Dark_Spell_Factory8", "Workshop9",
    "Barbarian14", "Archer15", "Giant15", "Goblin11", "Wall_Breaker15",
    "Balloon14", "Wizard15", "Healer12", "Dragon14", "PEKKA14",
    "Baby_Dragon13", "Miner13", "Electro_Dragon10", "Yeti9",
    "Dragon_Rider7", "Electro_Titan6", "Root_Rider5", "Thrower5",
    "Valkyrie13", "Wall20", "Air_Defense17", "Hidden_Tesla18",
    "Ricochet_Cannon5", "Multi-Archer_Tower5", "Spring_Trap14",
    "Town_Hall19", "Gold_Storage20", "Elixir_Storage20",
    "Dark_Elixir_Storage14", "Clan_Castle15", "Laboratory17",
    "Spell_Factory10", "Hero_Hall13",
    "Meteor_Golem4", "Minion15", "Hog_Rider16", "Golem16", "Witch9",
    "Lava_Hound9", "Bowler11", "Headhunter5", "Flame_Flinger6",
    "Air_Bomb14", "Skeleton_Trap6", "Gold_Mine18", "Elixir_Collector18"
].some(k => props.folder.includes(k) || props.imgSrc.includes(k));

const imgSrcWebp = isKnownLocal ? localWebp : (isAbsolute ? imgSrcOriginal : linkPrefix + replaceFileExtension(imgSrcOriginal, ".webp"));
const imgLinkOriginal = isKnownLocal ? localOriginal : (isAbsolute ? imgSrcOriginal : linkPrefix + imgSrcOriginal);

const currentWebp = ref(imgSrcWebp);
const currentSrc = ref(imgLinkOriginal);

onMounted(() => {
    if (!isAbsolute && !isKnownLocal) {
        const testImg = new Image();
        testImg.referrerPolicy = "no-referrer";
        testImg.src = imgLinkOriginal;
        testImg.onerror = () => {
            currentWebp.value = localWebp;
            currentSrc.value = localOriginal;
        };
    }
});
</script>

<template>
    <div class="cp-unit-info">
        <picture :class="props.isSmallImg ? 'cp-unit-info-media cp-unit-info-media-sm' : 'cp-unit-info-media'">
            <source :srcset="currentWebp" type="image/webp" v-if="hasAdditionalSource" />
            <img referrerpolicy="no-referrer" :src="currentSrc" :alt="props.imgAlt" />
        </picture>
        <p v-if="props.description" v-html="props.description"></p>
    </div>
</template>

<style lang="scss">
@use '@/assets/mixins.scss' as *;

.cp-unit-info {
    text-align: center;
    margin: 0.75rem 0;

    p {
        font-weight: 700;
    }
}

.cp-unit-info-media {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 240px;

    img {
        width: auto;
        height: auto;
    }
}

.cp-unit-info-media-sm {
    height: 160px;
}

@media (min-width: $cp-col-tablat) {
    .cp-unit-info-media {
        height: 300px;
    }
    
    .cp-unit-info-media-sm {
        height: 200px;
    }
}
</style>
