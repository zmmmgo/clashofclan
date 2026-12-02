<script setup>
import { onMounted, ref } from "vue";
import { getFileExtension, replaceFileExtension, getConvertWebpInfo} from "@/assets/global/utils.js";

const props = defineProps({
    name: {
        type: String,
        required: true
    },
    imgSrc: {
        type: String,
        required: true
    },
    link: {
        type: String,
        required: true
    },
    lazyLoading: {
        type: Boolean,
        default: true
    }
});

const unitLinkRef = ref();
const link = "/upgrade/" + props.link;

// 图片相关
const imgSrcOriginal = props.imgSrc;
const imgExtension = getFileExtension(imgSrcOriginal);
const hasAdditionalSource = getConvertWebpInfo(imgExtension);
const loadingValue = props.lazyLoading ? "lazy" : "eager";

onMounted(() => {
    // 确定图片链接
    const refDom = unitLinkRef.value;
    let imgWebpLink;
    let imgOriginalLink;

    if (imgSrcOriginal === "") {
        imgWebpLink = "https://static.clashpost.com/global/None.webp";
        imgOriginalLink = "https://static.clashpost.com/global/None.png";
    } else if (imgSrcOriginal.startsWith("http://") || imgSrcOriginal.startsWith("https://") || imgSrcOriginal.startsWith("/")) {
        imgWebpLink = imgSrcOriginal;
        imgOriginalLink = imgSrcOriginal;
    } else {
        const folder = refDom.parentNode.getAttribute("data-folder");
        const linkPrefix = "https://static.clashpost.com/upgrade/" + folder + "/";
        const imgSrcWebp = replaceFileExtension(imgSrcOriginal, ".webp");
        imgWebpLink = linkPrefix + imgSrcWebp;
        imgOriginalLink = linkPrefix + imgSrcOriginal;
    }

    // 将图片链接写入 src
    const pictureDom = refDom.querySelector("picture");
    const folder = refDom.parentNode.getAttribute("data-folder");
    const localOriginal = "/images/upgrade/" + folder + "/" + imgSrcOriginal;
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
    ].some(k => props.link.includes(k) || props.imgSrc.includes(k));

    if (isKnownLocal) {
        if (hasAdditionalSource) {
            pictureDom.querySelector("source")?.setAttribute("srcset", localWebp);
        }
        pictureDom.querySelector("img")?.setAttribute("src", localOriginal);
        return;
    }

    const testImg = new Image();
    testImg.referrerPolicy = "no-referrer";
    testImg.src = imgOriginalLink;
    testImg.onload = () => {
        if (hasAdditionalSource) {
            pictureDom.querySelector("source").setAttribute("srcset", imgWebpLink);
        }
        pictureDom.querySelector("img").setAttribute("src", imgOriginalLink);
    };
    testImg.onerror = () => {
        if (hasAdditionalSource) {
            pictureDom.querySelector("source").setAttribute("srcset", localWebp);
        }
        pictureDom.querySelector("img").setAttribute("src", localOriginal);
    };
});
</script>

<template>
    <a class="cp-unit-card" :href="link" ref="unitLinkRef">
        <picture class="cp-unit-media">
            <source srcset="https://static.clashpost.com/global/image-placeholder.svg" type="image/webp" v-if="hasAdditionalSource" />
            <img :loading="loadingValue" referrerpolicy="no-referrer" src="https://static.clashpost.com/global/image-placeholder.svg" alt="" />
        </picture>
        <div class="cp-unit-text">{{ name }}</div>
    </a>
</template>

<style lang="scss">
@use '@/assets/mixins.scss' as *;

.cp-unit-card {
    width: 4.25rem;
    min-height: 5.375rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    margin: 1rem 0.5rem;
    padding-bottom: 0.375rem;
    border-radius: 0.375rem;
    border: var(--cp-border-light);

    &:hover, &:focus {
        text-decoration: none;
    }

    &:hover {
        background-color: rgb(243, 244, 246);
        border: 0.1rem solid rgb(209, 213, 219);
    }

    &:focus {
        border: 0.1rem solid var(--cp-primary-light);
    }
}

.cp-theme-dark .cp-unit-card {
    border: var(--cp-border-dark);

    &:hover {
        background-color: rgb(38, 38, 38);
        border: 0.1rem solid rgb(64, 64, 64);
    }

    &:focus {
        border: 0.1rem solid var(--cp-primary-dark);
    }
}

.cp-unit-media {
    display: flex;
    justify-content: center;
    align-items: flex-end;
    width: 100%;
    height: 4.5rem;
    padding: 0.375rem 0;
}

@media (min-width: 600px) {
    .cp-unit-card {
        width: 5.25rem;
        min-height: 6.25rem;
    }

    .cp-unit-media {
        height: 5.625rem;
    }
}

@media (min-width: $cp-col-tablat-big) {
    .cp-unit-card {
        margin: 1rem 0.75rem;
        width: 5.625rem;
        min-height: 7.5rem;
    }

    .cp-unit-media {
        height: 6.375rem;
    }
}

.cp-unit-text {
    margin: auto;
    text-align: center;
    line-height: 1.25;
}
</style>