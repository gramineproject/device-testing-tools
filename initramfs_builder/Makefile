.PHONY: all
all: initramfs.cpio.gz

BUSYBOX_MIRRORS := https://busybox.net/downloads
BUSYBOX_FNAME := busybox-1.34.1
BUSYBOX_PACKED_EXT := .tar.bz2
BUSYBOX_SHA256 := 415fbd89e5344c96acf449d94a6f956dbed62e18e835fc83e064db33a34bd549
BUSYBOX_SRC_DIR := src

INITRAMFS_DIR := initramfs

busybox$(BUSYBOX_PACKED_EXT):
	../tools/download --timeout 60 --output $@ --sha256 $(BUSYBOX_SHA256) \
		$(foreach mirror,$(BUSYBOX_MIRRORS),--url $(mirror)/$(BUSYBOX_FNAME)$(BUSYBOX_PACKED_EXT))

$(BUSYBOX_SRC_DIR)/.unpacked: busybox$(BUSYBOX_PACKED_EXT)
	$(RM) -r $(BUSYBOX_SRC_DIR)
	mkdir $(BUSYBOX_SRC_DIR)
	tar -C $(BUSYBOX_SRC_DIR) --strip-components=1 -xf $<
	touch $@

$(BUSYBOX_SRC_DIR)/.config: $(BUSYBOX_SRC_DIR)/.unpacked
	$(MAKE) -C $(BUSYBOX_SRC_DIR) clean
	$(MAKE) -C $(BUSYBOX_SRC_DIR) defconfig
	sed -e 's/.*CONFIG_STATIC is not set.*/CONFIG_STATIC=y/' -i $@
	# `tc` uses CBQ definitions removed from Linux 6.8 UAPI headers; the VM doesn't need it
	sed -e 's/^CONFIG_TC=y/# CONFIG_TC is not set/' -i $@

$(BUSYBOX_SRC_DIR)/busybox: $(BUSYBOX_SRC_DIR)/.config
	$(MAKE) -C $(BUSYBOX_SRC_DIR)

$(BUSYBOX_SRC_DIR)/_install/bin/busybox: $(BUSYBOX_SRC_DIR)/busybox
	$(MAKE) -C $(BUSYBOX_SRC_DIR) install

$(INITRAMFS_DIR)/bin/busybox: $(BUSYBOX_SRC_DIR)/_install/bin/busybox
	$(RM) -r $(INITRAMFS_DIR) && mkdir $(INITRAMFS_DIR)
	cp -r $(BUSYBOX_SRC_DIR)/_install/. $(INITRAMFS_DIR)

INIT_FILES := init new_init

$(addprefix $(INITRAMFS_DIR)/,$(INIT_FILES)): $(INITRAMFS_DIR)/%: % $(INITRAMFS_DIR)/bin/busybox
	cp $< $@

MODULES := 9p 9pnet_virtio virtio_pci overlay

# This might generate duplicate commands, which will throw some warning when executed. Since getting
# rid of duplicates in bash would be cumbersome and these warnings are harmless, we leave it as is.
insert_modules.sh:
	@rm -f $@
	@for mod in $(MODULES); do \
		mod_re=$$(echo "$$mod" | sed 's/[-_]/[-_]/g'); \
		if ! grep -qE "/$${mod_re}\.ko" /lib/modules/$(shell uname -r)/modules.builtin 2>/dev/null; then \
			modprobe --show-depends "$$mod" >> $@ || exit 1; \
		fi; \
	done
	sed -i '/builtin/d' $@

$(INITRAMFS_DIR)/insert_modules.sh: insert_modules.sh $(INITRAMFS_DIR)/bin/busybox
	mkdir -p $(INITRAMFS_DIR)/modules
	cp -t $(INITRAMFS_DIR)/modules $(shell sed 's/insmod//' $< 2>/dev/null) || true
	# busybox insmod can't load compressed modules (e.g. Ubuntu's .ko.zst), so decompress them
	cd $(INITRAMFS_DIR)/modules && for f in *.ko.*; do \
		case "$$f" in \
			*.ko.zst) zstd -dqf --rm "$$f" ;; \
			*.ko.xz)  xz -df "$$f" ;; \
			*.ko.gz)  gzip -df "$$f" ;; \
		esac || exit 1; \
	done
	sed -e 's/insmod \(.*\)\//insmod \/modules\//' -e 's/\.ko\.\(zst\|xz\|gz\)/.ko/' $< > $@

initramfs.cpio.gz: $(addprefix $(INITRAMFS_DIR)/,$(INIT_FILES)) $(INITRAMFS_DIR)/insert_modules.sh
	cd $(INITRAMFS_DIR) && find . | cpio -o -H newc -R +0:+0 | gzip -9 > ../$@

.PHONY: clean
clean:
	$(RM) -r $(INITRAMFS_DIR) initramfs.cpio.gz insert_modules.sh

.PHONY: distclean
distclean: clean
	$(RM) -r busybox$(BUSYBOX_PACKED_EXT) $(BUSYBOX_SRC_DIR)
