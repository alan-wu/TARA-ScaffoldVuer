<template>
  <div class="scaffold-container" ref="taraContainer">
    <div v-if="readyForDisplay" class="scaffold-container">
      <el-menu
        v-if="true"
        :ellipsis="true"
        class="el-menu-popper-demo"
        mode="horizontal"
        :popper-offset="8"
        :teleported="false"
        style="max-width: 350px"
      >
        <el-sub-menu index="1" :teleported="false">
          <template #title>
            <el-icon><ElIconView /></el-icon>
            <span>{{ `${intMode} mode` }}</span>
          </template>
          <el-menu-item index="view" @click="intMode = 'View'">View</el-menu-item>
          <el-menu-item index="create" @click="intMode = 'Create'">Create</el-menu-item>
          <el-menu-item index="edit" @click="intMode = 'Edit'">Edit</el-menu-item>
          <el-menu-item index="rename" @click="intMode = 'Rename'">Rename</el-menu-item>
          <el-menu-item index="delete" @click="intMode = 'Delete'">Delete</el-menu-item>
        </el-sub-menu>
        <el-menu-item index="reset" @click="resetView()">
          <template #title>
            <el-icon><ElIconRefresh /></el-icon>
            <span>Reset View</span>
          </template>
        </el-menu-item>
        <el-sub-menu index="2" :teleported="false">
          <template #title>
            <el-icon><ElIconFolderOpened /></el-icon>
            <span>Annotation</span>
          </template>
          <el-menu-item index="default" @click="readPremadeAnnotations()">
            Load default
          </el-menu-item>
          <el-menu-item @click="importLocalAnnotationsTrigger" index="import">
            Import
            <input
              id="annotations-upload"
              type="file"
              accept="application/json"
              @change="importLocalAnnotations"
            />
          </el-menu-item>
          <el-menu-item index="export" @click="exportLocalAnnotations()">Export</el-menu-item>
        </el-sub-menu>
        <el-menu-item index="help" @click="openHelp()">
          <template #title>
            <el-icon><ElIconQuestionFilled /></el-icon>
            <span>Help</span>
          </template>
        </el-menu-item>
      </el-menu>
      <ScaffoldVuer
        ref="scaffold"
        class="vuer main-column"
        :class="['vuer', isDrawerOpen ? 'collapsed' : '']"
        :display-u-i="displayUI"
        :url="sURL"
        :display-latest-changes="false"
        :display-minimap="false"
        :display-markers="false"
        :enableOpenMapUI="false"
        :enableLocalAnnotations="true"
        :annotationIgnoreResource="true"
        :marker-cluster="false"
        :positionalRotation="positionalRotation"
        :show-colour-picker="true"
        :render="true"
        @check-changed="checkChanged"
        @create-group-suggestions="createGroupSuggestions"
        @create-region-suggestions="createRegionSuggestions"
        @on-ready="onReady"
        @scaffold-selected="onSelected"
        @user-primitives-updated="userPrimitivesUpdated"
        @zinc-object-added="objectAdded"
      >
        <template v-slot:treeSlot>
          <!--
          <el-row v-if="!imagesInit && requireTexture && textureUrl">
            <el-button
              size="small"
              :icon="ElIconPicture"
              @click="readTexture()">
              Load images
            </el-button>
          </el-row>
          -->
          <el-row>
            <el-col :span="12">
              <el-checkbox
                class="display-checkbox"
                v-model="opaque"
                @change="toggleOpaque"
                size="small"
              >
                Opaque surfaces
              </el-checkbox>
            </el-col>
            <el-col :span="12">
              <el-checkbox
                class="display-checkbox"
                v-if="numberOfPointsGraphics > 0"
                v-model="labelVisibility"
                @change="toggleLabelVisibility"
                size="small"
              >
                Display Labels
              </el-checkbox>
            </el-col>
          </el-row>
          <el-divider class="divider" />
        </template>
      </ScaffoldVuer>
      <SideBar
        v-if="acupoints && Object.keys(acupoints).length > 0"
        ref="sideBar"
        class="side-bar main-column"
        :visible="true"
        :activeTabId="1"
        :tabs="sidebarTabs"
        :open-at-start="false"
        :acupointsInfoList="acupoints"
        @acupoints-clicked="onAcupointsClicked"
        @acupoints-hovered="onAcupointsHovered"
        @acupoints-result="onAcupointsResult"
        @vue:mounted="onSidebarMount"
      />
    </div>
    <div v-else class="scaffold-container">
      <FileInput
        :maskURL="mURL"
        :scaffoldURL="sURL"
        :textureURL="tURL"
        :requireTexture="requireTexture"
        @updateURLs="updateURLs"
      />
    </div>
  </div>
</template>

<script>
/* eslint-disable no-alert, no-console */
//import { getMergedGeometry, scaffoldSmoothing } from "../scripts/Utilities.js";
import { demoFilters } from '../data/demoFilters.js';
import { markRaw, shallowRef } from 'vue';
import { ElMessage } from 'element-plus';
import { readNIFTIFromSource } from './niftiReader.js';
import { SideBar } from '@abi-software/map-side-bar';
import '@abi-software/map-side-bar/dist/style.css';
import { ScaffoldVuer } from '@abi-software/scaffoldvuer';
import '@abi-software/scaffoldvuer/dist/style.css';
//import { dataPoints } from '../data/points.js';
import { new_annotations } from '../data/annotations.js';
import {
  DataAnalysis as ElIconDataAnalysis,
  EditPen as ElIconEditPen,
  FolderOpened as ElIconFolderOpened,
  Picture as ElIconPicture,
  Refresh as ElIconRefresh,
  QuestionFilled as ElIconQuestionFilled,
  View as ElIconView,
} from '@element-plus/icons-vue';
import scaffoldMixin from '../mixins/scaffold.vue';
import {
  ElButton as Button,
  ElCheckbox as Checkbox,
  ElCol as Col,
  ElDivider as Divider,
  ElIcon as Icon,
  ElInput as Input,
  ElInputNumber as InputNumber,
  ElMenu as Menu,
  ElMenuItem as MenuItem,
  ElSubMenu as SubMenu,
  ElPopover as Popover,
  ElRadio as Radio,
  ElRadioGroup as RadioGroup,
  ElRow as Row,
  ElSwitch as Switch,
} from 'element-plus';
import 'element-plus/es/components/message/style/css'; // this is only needed if the page also used ElMessage
import FileInput from './FileInput.vue';

const convertFromPrimitivesName = (original) => {
  let name = original.substring(0, original.indexOf(' '));
  if (name) {
    name = `${name.substring(0, 2)} ${name.substring(2, 4)}`;
  } else {
    name = original;
  }
  return name;
};

export default {
  name: 'SimpleTexture',
  components: {
    Button,
    Checkbox,
    Col,
    Divider,
    FileInput,
    Icon,
    Input,
    InputNumber,
    Menu,
    MenuItem,
    Popover,
    Radio,
    RadioGroup,
    Row,
    Switch,
    ElIconEditPen,
    ElIconFolderOpened,
    ElIconPicture,
    ElIconRefresh,
    ElIconQuestionFilled,
    ElIconView,
    ScaffoldVuer,
    SideBar,
    SubMenu,
  },
  mixins: [scaffoldMixin],
  data: function () {
    return {
      acupointsLabelOn: false,
      alignPoint: false,
      bodyScaffolds: [],
      bodySegmentation: undefined,
      displayAxis: false,
      fileConfirmed: false,
      glyphs: markRaw([]),
      opaque: true,
      readPremade: false,
      displayUI: true,
      imagesInit: false,
      ElIconDataAnalysis: shallowRef(ElIconDataAnalysis),
      ElIconEditPen: shallowRef(ElIconEditPen),
      ElIconFolderOpened: shallowRef(ElIconFolderOpened),
      ElIconQuestionFilled: shallowRef(ElIconQuestionFilled),
      intMode: 'View',
      coordinatesClicked: [],
      positionalRotation: true,
      needlesInfo: {},
      infoVisible: false,
      sidebarTabs: [{ title: 'Acupoints', id: 1, type: 'acupoints' }],
      messageSettings: {
        duration: 0,
        message: 'Downloading Texture',
      },
      showTextureOnClick: false,
      texture: undefined,
      mURL: undefined,
      sURL: undefined,
      tURL: undefined,
    };
  },
  props: {
    consoleOn: {
      type: Boolean,
      default: false,
    },
    confirmRequired: {
      type: Boolean,
      default: false,
    },
    pointTolerance: {
      type: Number,
      default: 20,
    },
  },
  computed: {
    readyForDisplay: function () {
      //return true;
      if ((!this.confirmRequired || (this.confirmRequired && this.fileConfirmed)) && this.sURL) {
        return !this.requireTexture || this.tURL;
      }
      return false;
    },
  },
  watch: {
    intMode: {
      handler: function (value) {
        if (this.$refs.scaffold) {
          this.$refs.scaffold.cancelCreate();
          if (value === 'Create') {
            this.$refs.scaffold.createData.shape = 'Point';
          } else {
            this.$refs.scaffold.createData.shape = '';
          }
        }
      },
    },
  },
  created: function () {
    this.mURL = this.maskUrl;
    this.sURL = this.url;
    this.tURL = this.textureUrl;
  },
  mounted: function () {
    this._createLinesLength = 100;
    this._pickableObjects = [];
    this.acupointsInfo = true;
  },
  methods: {
    addPremadePoints: function () {
      const viewer = this.$refs.scaffold;
      const scene = viewer.$module.scene;
      //for torso
      //const points = [
      //  [211.58, 22.313, -407.20],
      //  [61.66, 99.09, -353.20],
      //  [91.28, 105.74, -332.80],
      //  [44.73, 99.09, -301.60],
      //  [82.21, 97.88, -264.40],
      //  [217.63, 21.10, -254.80],
      //  [-65.90, 48.31, -257.20],
      //  [189.22, 63.42, -246.40],
      //];
      //for whole body

      this.loadingPredefined = true;
      const points = dataPoints.markups[0].controlPoints;
      points.forEach((point) => {
        const pointName = point.label;
        const object = scene.createPoints(
          'acupoints',
          pointName,
          [point.position],
          pointName,
          0xffff00,
        );
        this.$refs.scaffold.addAndEditAnnotations(
          'acupoints',
          pointName,
          object.zincObject,
          'Create',
        );
        object.zincObject.isEditable = true;
      });

      /*

      const points = [
        [80.066, 226.318, 940.800],
        [541.301, 263.315, 1164],
        [361.863, 267.015, 112.800],
        [360.630, 335.460, 108],
        [363.097, 301.546, 190.800]
      ];
      const pointName = "point_";
      let order = 1;
      this.loadingPredefined = true;
      points.forEach((point) => {
        const object = scene.createPoints(
          "acupoints",
          `${pointName}${order}`,
          [point],
          `point_${order}`,
          0xffff00,
        );
        this.$refs.scaffold.addAndEditAnnotations("acupoints", `point_${order}`,
          object.zincObject, "Create");
        object.zincObject.isEditable = true;
        order++;
      });
      */
      this.loadingPredefined = false;
    },
    readPremadeAnnotations: function () {
      this.readAnnotations(new_annotations);
      const viewer = this.$refs.scaffold;
      const rootRegion = viewer.$module.scene.getRootRegion();
      const targetRegion = rootRegion.findChildFromPath('acupoints');
      if (targetRegion) {
        viewer.setRegionCheckboxDisabled(targetRegion, true, true);
      }
      this.readPremade = true;
    },
    checkChanged: function (data) {
      if (data.region) {
        if (data.region.getName() === 'acupoints') {
          this.acupointsIsChecked = data.isChecked;
          if (this.acupointsIsChecked) {
            data.region.hideAllPrimitives();
            this.resetVisibility();
          }
        }
      }
    },
    createGroupSuggestions: function (data) {
      if (data) {
        data.cb(this.suggestAcupoints(data.term));
      }
    },
    createRegionSuggestions: function (data) {
      if (data) {
        data.cb(this.suggestAcupoints(data.term));
      }
    },
    importLocalAnnotationsTrigger: function () {
      const selectedFile = document.getElementById('annotations-upload')?.click();
    },
    onReady: async function () {
      //this.addPremadePoints();
      this.$refs.scaffold.backgroundChangeCallback('black');
      sessionStorage.setItem('anonymous-annotation', JSON.stringify([]));
      this.readAcupoints();
      if (this.annotationUrl) {
        this.readAnnotationsFromURL(this.annotationUrl);
      }
      await this.readTexture();
      if (this.displayAxis) {
        this.$refs.scaffold.createAxisDisplay(false);
        this.$refs.scaffold.enableAxisDisplay(true, false);
      }
      if (this.$refs.scaffold) {
        const Zinc = this.$refs.scaffold.$module.Zinc;
        const scene = this.$refs.scaffold.$module.scene;
        this._rayCaster = new Zinc.RayCaster(scene, scene, undefined, undefined);
      }
    },
    openHelp: function () {
      window.open(
        'https://github.com/ABI-Software/TARA-ScaffoldVuer/blob/acupoint/README.md#overview',
        '_blank',
      );
    },
    setbodySegmentationPickable: function (flag) {
      if (this.bodySegmentation) {
        this.bodySegmentation.setIsPickable(flag);
      }
    },
    objectAdded: function (zincObject) {
      const segs = ['Thresholding Seg', 'Stretch nnUnet Seg', 'Segmentation'];

      if (!zincObject.isLines2) {
        const regionName = zincObject.region?.getName();
        if (regionName && regionName === 'skin') {
          zincObject.setIsPickable(false);
          this.bodyScaffolds.push(zincObject);
          this.bodySegmentation = markRaw(zincObject);
        }
        if (zincObject.groupName === 'Body') {
          zincObject.userData.highlightColour = [0.1, 0, 0];
          zincObject.userData.selectedColour = [0, 0.1, 0];
          if (!this.opaque) zincObject.setAlpha(0.7);
          zincObject.setVisibility(false);
          this.bodyScaffolds.push(zincObject);
          this.bodySegmentation = markRaw(zincObject);
        }
        if (zincObject.groupName === 'Scaffold') {
          zincObject.userData.selectedColour = [0, 0.1, 0];
          zincObject.userData.highlightColour = [0.1, 0, 0];
          if (!this.opaque) zincObject.setAlpha(0.7);
          zincObject.setVisibility(false);
          this.bodyScaffolds.push(zincObject);
        }
        if (segs.includes(zincObject.groupName)) {
          zincObject.userData.highlightColour = [0.1, 0, 0];
          zincObject.userData.selectedColour = [0, 0.1, 0];
          if (!this.opaque) zincObject.setAlpha(0.7);
          this.bodyScaffolds.push(zincObject);
        }
        if (zincObject.groupName === 'Stretch nnUnet Seg') {
          zincObject.setVisibility(false);
        }
        if (zincObject.groupName === 'iso_block') {
          this.bodySegmentation = markRaw(zincObject);
          const mesh = zincObject.getMorph();
          /*
          if (mesh) {
            //scaffoldSmoothing(mesh.geometry, 3, 0.5);
            //console.log("Done")
            const newGeometry = getMergedGeometry(mesh.geometry);
            if (newGeometry) {
              mesh.geometry.dispose();
              mesh.geometry = newGeometry;
            }
          }
          */
          //scaffoldSmoothing(this.bodySegmentation, 3, 0.5);
          this.bodySegmentation.setPosition(-240, -259, -445.6);
          const group = this.bodySegmentation.getGroup();
          group.scale.set(1.2, 1.2, 1.2);
          group.updateMatrix();
          this.bodySegmentation.boundingBoxUpdateRequired = true;
          const morph = zincObject.getGroup();
          if (morph && morph.position) {
            zincObject.userData.originalPos = [
              morph.position.x,
              morph.position.y,
              morph.position.z,
            ];
          }
        }
        this._pickableObjects.push(zincObject);
        if (zincObject.isGlyphset) {
          zincObject.setScaleAll(2);
          this.glyphs.push(zincObject);
        } else if (zincObject.isPointset) {
          zincObject.setSize(15);
          //if (!this.loadingPredefined) {

          //}
          const info = this.addAcupointsInfo(zincObject, true);
          if (info?.onMRI) {
            zincObject.setColourHex(0x57ff24);
          } else {
            zincObject.setColourHex(0xff5724);
          }
        } else {
          if (zincObject.groupName === 'undefined' && zincObject._lod?._material?.side) {
            zincObject._lod._material.side = THREE.FrontSide;
          }
        }
      } else {
        this.userPrimitivesUpdated({ zincObject });
      }
      this.$refs.scaffold.cancelCreate();
      //this.$refs.scaffold.createData.shape = "";
    },
    screenCapture: function () {
      this.$refs.scaffold.captureScreenshot('capture.png');
    },
    setupDemoFilters: function () {
      if (this.$refs.sideBar) {
        this.$refs.sideBar.openAcupointsSearch(demoFilters, '');
      }
    },
    setupDemo: function () {
      if (!this.readPremade) {
        this.readPremadeAnnotations();
      }
      this.setupDemoFilters();
    },
    readTexture: async function () {
      this.imagesInit = true;
      const viewer = this.$refs.scaffold;
      viewer.offlineAnnotationEnabled = true;
      if (this.consoleOn) console.log('Lines length', this._createLinesLength);
      const Zinc = this.$refs.scaffold.$module.Zinc;
      if (this.tURL) {
        const ele = this.$refs.taraContainer;
        const original = ElMessage({
          message: 'Downloading texture',
          showClose: true,
          duration: 0,
          appendTo: ele,
        });
        const newTexture = await readNIFTIFromSource(Zinc, this.tURL, true, this.mURL);
        if (newTexture) {
          ElMessage({
            message: 'Texture loaded Successfully',
            showClose: true,
            duration: 6000,
            type: 'success',
            appendTo: ele,
          });
          original.close();
          newTexture.setIsPickable(false);
          viewer.$module.scene.addZincObject(newTexture);
          viewer.$module.scene.viewAll();
          this.calculateTextureCentre(newTexture);
          newTexture.setVisibility(false);
          newTexture.setBrightness(0.38);
          newTexture.setContrast(3.5);
          this.texture = markRaw(newTexture);
        } else {
          ElMessage({
            message: 'Unable to load texture',
            showClose: true,
            duration: 6000,
            type: 'error',
            appendTo: ele,
          });
          original.close();
        }
      }
    },
    onSelected: function (data) {
      if (data && data.length > 0 && data[0].data.group) {
        if (this.consoleOn) {
          console.log(data[0].extraData.intersects);
          console.log(data[0], data[0].extraData.intersected);
        }
        if (!this.loadingPredefined) {
          if (data && data.length > 0) {
            const zincObject = data[0].data?.zincObject;
            if (zincObject.isGlyphset || zincObject.isPointset) {
              let label = zincObject.groupName;
              if (data[0].data.group && zincObject.isGlyphset) {
                label = convertFromPrimitivesName(data[0].data.group);
              }
              if (this.intMode === 'View') {
                if (label && label.trim()) {
                  if (this.texture && this.showTextureOnClick) {
                    if (data[0]?.extraData.worldCoords) {
                      const normalised = this.texture.getPositionInBox(data[0]?.extraData.worldCoords);
                      const z = normalised[2];
                      const newSettings = { direction: 'z', value: z };
                      this.texture.createSlide(newSettings);
                    }
                  }
                }
              }
              if (zincObject.isPointset && zincObject.isEditable) {
                if (this.intMode === 'Edit') {
                  this.$refs.scaffold.activateEditingMode(data);
                } else if (this.intMode === 'Rename') {
                  this.$refs.scaffold.activateRenamingMode(data);
                } else if (this.intMode === 'Delete') {
                  this.$refs.scaffold.activateDeleteMode(data);
                }
              }
              if (this.alignPoint && data.length === 1 && zincObject.isGlyphset) {
                const { point, normal } = this.findNearestPointAndNormalFromObject(zincObject);
                this.setViewWithPointAndNormalV3(point, normal);
              }
            } else if (
              this.intMode === 'Create' &&
              data[0].extraData.worldCoords &&
              data[0].extraData.intersected?.face
            ) {
              this.addPoint(data, data[0].extraData.worldCoords);
            } else if (this.intMode === 'Edit') {
              //if (this.$refs.scaffold.createData)
              if (this.$refs.scaffold.createData.editingIndex > -1) {
                this.$refs.scaffold.draw(data);
              }
            }
          }
        }
      }
    },
    toggleOpaque: function (val) {
      if (val) {
        this.bodyScaffolds.forEach((scaffold) => scaffold.setAlpha(1.0));
      } else {
        this.bodyScaffolds.forEach((scaffold) => scaffold.setAlpha(0.7));
      }
    },
    updateURLs: function (data) {
      if (data.scaffold && (!this.requireTexture || data.texture)) {
        this.sURL = data.scaffold;
        this.mURL = data.mask;
        this.tURL = data.texture;
        this.fileConfirmed = true;
      }
    },
  },
};
</script>

<style scoped lang="scss">
@import '../assets/styles.scss';

.display-checkbox,
.opqaue-button {
  margin-top: 8px;
}

.divider {
  margin-top: 8px;
  margin-bottom: 0px;
}

:deep(.el-menu-popper-demo) {
  position: absolute;
  z-index: 2;
  left: 0px;
  position: absolute;
  background-color: rgba(255, 255, 255, 0.8);
  height: 30px;
}
</style>
