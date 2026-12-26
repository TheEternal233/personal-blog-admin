<script setup lang="ts">
import { reactive, ref, onMounted } from "vue";
import dayjs from "dayjs";
import StationmasterInfo from "./stationmaster-info/index.vue";
import WebInfo from "./web-info/index.vue";
import { websiteInfo } from "~/api/blog/webInfo";

const data = reactive(["站长信息", "网站信息"]);
const value = ref(data[0]);
const info = ref({
  webmasterName: "",
  webmasterCopy: "",
  githubLink: "",
  giteeLink: "",
  websiteName: "",
  headerNotification: "",
  sidebarAnnouncement: "",
  startTime: dayjs(),
  recordInfo: "",
});
const loading = ref(true);

onMounted(() => {
  websiteInfo()
    .then((res) => {
      if (res.code === 200 && res.data) {
        info.value = { ...info.value, ...res.data };
        if (res.data.startTime) {
          info.value.startTime = dayjs(res.data.startTime);
        }
      }
    })
    .finally(() => (loading.value = false));
});

const resetStationmasterInfo = () => {
  Object.assign(info.value, {
    webmasterName: "",
    webmasterCopy: "",
    githubLink: "",
    giteeLink: "",
  });
};

const resetWebInfo = () => {
  Object.assign(info.value, {
    websiteName: "",
    headerNotification: "",
    sidebarAnnouncement: "",
    startTime: dayjs(),
    recordInfo: "",
  });
};

const isDark = ref(useDark().value);
</script>

<template>
  <div class="info-page">
    <div class="info-page-header">
      <h2>信息管理</h2>
    </div>
    <div class="info-page-content">
      <div
        class="info-page-card"
        :style="{
          background: isDark ? 'none' : 'white',
        }"
      >
        <a-segmented
          v-model:value="value"
          :options="data"
          style="margin-bottom: 20px"
        />

        <div v-show="value === '站长信息'" class="info_container">
          <a-spin :spinning="loading">
            <StationmasterInfo
              v-if="!loading"
              :info="info"
              @reset:stationmaster:info="resetStationmasterInfo"
            />
          </a-spin>
        </div>

        <div v-show="value === '网站信息'" class="info_container">
          <a-spin :spinning="loading">
            <WebInfo
              v-if="!loading"
              :info="info"
              @reset:web:info="resetWebInfo"
            />
          </a-spin>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.info-page {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  padding: 0 24px;
  box-sizing: border-box;
}

.info-page-header {
  padding: 16px 0;
  margin-bottom: 24px;
}

.info-page-content {
  flex: 1;
  width: 100%;
}

.info-page-card {
  // 🔥 关键1：卡片撑满整个右侧区域
  width: 100%;
  height: 100%;
  padding: 20px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
}

.info_container {
  flex: 1;
  width: 100%;
  // 🔥 关键2：让子组件在卡片里居中
  display: flex;
  justify-content: center;
  align-items: flex-start;
}
</style>