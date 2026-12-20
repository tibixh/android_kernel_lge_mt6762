MTK_PLATFORM := $(CONFIG_MTK_PLATFORM)
ifeq ($(CONFIG_MTK_CMDQ_TAB), y)
	CMDQ_VER := v2
else
	CMDQ_VER := v3
endif

ccflags-y += -I$(srctree)/drivers/misc/mediatek/cmdq/$(CMDQ_VER) \
	     -I$(srctree)/drivers/misc/mediatek/cmdq/$(CMDQ_VER)/$(MTK_PLATFORM) \
	     -I$(srctree)/drivers/misc/mediatek/mdp \
	     -I$(srctree)/drivers/misc/mediatek/m4u/$(MTK_PLATFORM) \
	     -I$(srctree)/drivers/misc/mediatek/smi \
	     -I$(srctree)/drivers/iommu \
	     -I$(srctree)/drivers/staging/android/ion \
	     -I$(srctree)/drivers/staging/android/ion/mtk

obj-y += mdp_ioctl_ex.o
obj-y += mdp_m4u.o
