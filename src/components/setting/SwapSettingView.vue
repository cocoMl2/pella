<template>
  <div :class='[ "row", localStore.setting.extensionMode ? "setting-item-inner-padding" : "" ]'>
    <div class='flex items-center justify-center'>
      <q-icon name='bi-box-seam' size='16px' />
    </div>
    <div class='label-text-small page-item-x-margin-left'>
      Swap application and creation chain
    </div>
    <div class='word-break-all vertical-menus-margin extra-margin-bottom'>
      <div class='vertical-menus-margin text-grey-8 text-bold decorate-underline row flex items-center' :style='{ paddingBottom: "4px" }'>
        Swap application
      </div>
      <div class='vertical-menus-margin text-grey-8 row flex items-center' :style='{ paddingBottom: "4px" }'>
        <div>Application ID</div>
        <q-icon
          v-if='editingSwapApplication' name='bi-save' size='16px' class='page-item-x-margin-left cursor-pointer'
          @click='onSaveSwapApplicationId'
        />
        <q-icon
          v-else name='bi-pencil-square' size='16px' class='page-item-x-margin-left cursor-pointer'
          @click='editingSwapApplication = true'
        />
      </div>
      <q-input
        v-model='swapApplicationId' v-if='editingSwapApplication' autogrow hide-bottom-space
        type='textarea' :style='{marginTop: "-10px"}'
      />
      <p v-else class='vertical-items-margin text-grey-6'>
        {{ swapApplicationId }}
      </p>
      <div class='vertical-menus-margin text-grey-8 row flex items-center' :style='{ paddingBottom: "4px" }'>
        <div>Creation chain</div>
        <q-icon
          v-if='editingSwapCreatorChain' name='bi-save' size='16px' class='page-item-x-margin-left cursor-pointer'
          @click='onSaveSwapCreatorChain'
        />
        <q-icon
          v-else name='bi-pencil-square' size='16px' class='page-item-x-margin-left cursor-pointer'
          @click='editingSwapCreatorChain = true'
        />
      </div>
      <q-input
        v-model='swapCreatorChain' v-if='editingSwapCreatorChain' autogrow hide-bottom-space
        type='textarea' :style='{marginTop: "-10px"}'
      />
      <p v-else class='vertical-items-margin text-grey-6'>
        {{ swapCreatorChain }}
      </p>
      <q-btn
        flat class='btn btn-alt vertical-menus-margin full-width' label='Submit'
        no-caps @click='onSubmit'
        :disable='!swapApplicationId?.length || !swapCreatorChain?.length'
      />
    </div>
  </div>
  <NamedApplicationBridge ref='namedApplicationBridge' v-model:named-applications='nameApplications' />
  <RpcOperationBridge ref='rpcOperationBridge' />
</template>

<script setup lang='ts'>
import { computed, ref, watch } from 'vue'
import { localStore } from 'src/localstores'
import { db } from 'src/model'
import { dbWallet } from 'src/controller'

import NamedApplicationBridge from '../bridge/db/NamedApplicationBridge.vue'
import RpcOperationBridge from '../bridge/rpc/OperationBridge.vue'

const rpcOperationBridge = ref<InstanceType<typeof RpcOperationBridge>>()

const nameApplications = ref([] as db.NamedApplication[])

const editingSwapApplication = ref(false)
const editingSwapCreatorChain = ref(false)

const swapApplication = computed(() => nameApplications.value.find((el) => el.applicationType === db.ApplicationType.SWAP))

const swapApplicationId = ref(swapApplication.value?.applicationId)
const swapCreatorChain = ref(swapApplication.value?.creatorChain)

watch(swapApplication, () => {
  swapApplicationId.value = swapApplication.value?.applicationId
  swapCreatorChain.value = swapApplication.value?.creatorChain
})

const namedApplicationBridge = ref<InstanceType<typeof NamedApplicationBridge>>()

const onSaveSwapApplicationId = () => {
  if (!swapApplicationId.value?.length) return
  editingSwapApplication.value = false
}

const onSaveSwapCreatorChain = () => {
  if (!swapCreatorChain.value?.length) return
  editingSwapCreatorChain.value = false
}

const onSubmit = async () => {
  if (!swapApplicationId.value?.length || !swapCreatorChain.value?.length) return

  const microchains = await dbWallet.microchains.toArray()

  for (const microchain of microchains) {
    // eslint-disable-next-line @typescript-eslint/no-unsafe-member-access, @typescript-eslint/no-unsafe-call
    rpcOperationBridge.value?.requestApplication(microchain.microchain, swapApplicationId.value, swapCreatorChain.value, db.ApplicationType.SWAP)
  }

  // eslint-disable-next-line @typescript-eslint/no-unsafe-member-access, @typescript-eslint/no-unsafe-call
  await namedApplicationBridge.value?.updateNamedApplication({
    ...swapApplication.value,
    applicationId: swapApplicationId.value,
    creatorChain: swapCreatorChain.value
  } as db.NamedApplication)
}

</script>
