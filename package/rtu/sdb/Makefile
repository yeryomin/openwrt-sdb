include $(TOPDIR)/rules.mk

PKG_NAME:=sdb
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL=git@github.com:yeryomin/student-database.git
PKG_SOURCE_DATE:=2026-12-18-1
PKG_SOURCE_VERSION:=20fb83857312f9f4c87a57c26b62930e8bba1cb2
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=Roman Yeryomin <roman@advem.lv>

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  SECTION:=RTU
  CATEGORY:=RTU
  DEPENDS:=
  TITLE:=Simple student database app
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/bin
	$(CP) $(PKG_BUILD_DIR)/sdb $(1)/bin/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
