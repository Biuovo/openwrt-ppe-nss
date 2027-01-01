include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk
include $(INCLUDE_DIR)/package.mk

PKG_NAME:=vmlinux-btf
PKG_VERSION:=$(LINUX_VERSION)
PKG_RELEASE:=$(LINUX_RELEASE)
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)
BTF_BLOB:=$(PKG_BUILD_DIR)/vmlinux-btf

define Package/vmlinux-btf
  SECTION:=kernel
  CATEGORY:=Kernel
  TITLE:=Kernel BTF (vmlinux) extracted from this build kernel
  URL:=https://kernel.org
  LICENSE:=GPL-2.0-only
  EXTRA_DEPENDS:=kernel (=$(LINUX_VERSION)~$(LINUX_VERMAGIC)-r$(LINUX_RELEASE))
endef

define Package/vmlinux-btf/description
  Detached BTF blob extracted from the exact vmlinux compiled in this buildroot.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(TARGET_CROSS)objcopy -O binary --only-section=.BTF $(LINUX_DIR)/vmlinux $(BTF_BLOB)
	@od -An -tx1 -N2 $(BTF_BLOB) | grep -q "9f eb" || { echo "Bad BTF magic in extracted blob"; exit 1; }
endef

define Build/Compile
endef

define Package/vmlinux-btf/install
	$(INSTALL_DIR) $(1)/usr/lib/debug/boot
	$(INSTALL_DATA) $(BTF_BLOB) $(1)/usr/lib/debug/boot/vmlinux
	$(LN) vmlinux $(1)/usr/lib/debug/boot/vmlinux-$(LINUX_VERSION)
endef

$(eval $(call BuildPackage,vmlinux-btf))
