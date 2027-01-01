# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=ovpn-backports
PKG_VERSION:=6.18
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/kmod-ovpn-backports
  SECTION:=kernel
  CATEGORY:=Kernel modules
  SUBMENU:=Network Support
  TITLE:=OpenVPN data channel offload (in-tree compat wrapper)
  DEPENDS:=+kmod-ovpn
  PKGARCH:=all
endef

define Package/kmod-ovpn-backports/description
  Compatibility metapackage that pulls in the in-tree Linux 6.18 ovpn
  kernel module (kmod-ovpn) in place of out-of-tree ovpn-backports.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Configure
endef

define Build/Compile
endef

define Package/kmod-ovpn-backports/install
	true
endef

$(eval $(call BuildPackage,kmod-ovpn-backports))
