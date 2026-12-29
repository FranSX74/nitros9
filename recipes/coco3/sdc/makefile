# CoCo 3 Level 2 on a CoCo SDC hard disk image (128 MiB).
#
# The image boots with the DOS command from SDC drive 0. It also runs on the
# MiSTer CoCo3 core, whose Multi-Pak slot 2 is a CoCo SDC. That core has an
# MC6809 and a clock at $FFC0 that clock2_jvemu reads: build with RTC=mister.
#
#   make                 software clock, for the real CoCo SDC
#   make RTC=mister      clock of the MiSTer CoCo3 core
#   make MULTIVUE=1      add the Multi-Vue desktop (gshell) from nitros9-apps

LEVEL = 2
RTC ?= soft

ifeq ($(RTC),mister)
RECIPE = coco3_sdc_mister
CLOCK = clock_60hz clock2_jvemu
else ifeq ($(RTC),soft)
RECIPE = coco3_sdc
CLOCK = clock_60hz clock2_soft
else
$(error Unsupported RTC "$(RTC)"; use RTC=soft or RTC=mister)
endif

# /DD and /SD0 are SDC drive 0; /SD1 is drive 1; /D0 and /D1 are floppies.
RBF = rbf.mn rbsuper.dr llcocosdc.dr ddsd0_cocosdc.dd sd0_cocosdc.dd \
	sd1_cocosdc.dd rb1773.dr d0_40d.dd d1_40d.dd
KERNEL_TRACK = $(REL) boot_sdc krn
CMDS_EXTRA = basic09 gfx gfx2 inkey runb syscall

SDC_SECTORS ?= 524288
OS9FORMAT_CMD = $(OS9) format -e -l$(SDC_SECTORS) -c4
STARTUP = startup.sdc
CLEAN_EXTRA = startup.sdc env.file helpmsg.mv

MULTIVUE ?= 0
MV_CMDS = gshell cocopr control demo fstat gcal gcalc gclock gport gprint gsort
ifeq ($(MULTIVUE),1)
CMDS_EXTRA += $(MV_CMDS)
RECIPE_DEPS = env.file
endif

include ../coco3.mak

MV_DIR ?= $(NITROS9_APPS_DIR)/multivue
MV_HELP = cocopr control gcal gcalc gclock gport gprint gshell

# The MiSTer clock module reads the date from the core, so do not ask for it.
# gshell needs the fonts, pointers and patterns in memory.
startup.sdc: $(NITROS9DIR)/level2/$(PORT)/startup FORCE
	$(if $(filter mister,$(RTC)),sed -e '/^setime/d' -e '/^\* Start system time/d',cat) $< >$@
ifeq ($(MULTIVUE),1)
	echo 'merge sys/stdfonts sys/stdptrs sys/stdpats_2 sys/stdpats_4 sys/stdpats_16' >>$@
	echo 'echo Type GSHELL for the Multi-Vue desktop' >>$@

vpath %.asm $(MV_DIR)/cmds_$(CPU)

env.file: $(MV_DIR)/sys/env.file
	sed -e 's|^RBFDEV=.*|RBFDEV=/DD,/SD1,/D0|' $< >$@

define RECIPE_INSTALL
	$(CPL) env.file $(1),SYS
	$(OS9ATTR_TEXT) $(1),SYS/env.file
	$(MERGE) $(SYSDIR)/helpmsg $(foreach h,$(MV_HELP),$(MV_DIR)/sys/$(h).hp) >helpmsg.mv
	$(CPL) -r helpmsg.mv $(1),SYS/helpmsg
	$(OS9ATTR_TEXT) $(1),SYS/helpmsg
	$(MAKDIR) $(1),CMDS/ICONS
	$(OS9COPY) $(MV_DIR)/icons/icon.demo $(1),CMDS/ICONS
	$(OS9ATTR_EXEC) $(1),CMDS/ICONS/icon.demo
	$(MAKDIR) $(1),DEMO
	$(CPL) $(MV_DIR)/demo/aif.dmo $(1),DEMO
	$(OS9ATTR_TEXT) $(1),DEMO/aif.dmo
endef
endif

# SDC sectors are 256 bytes; the booter and /DD use drive 0.
SDC_FLAGS = -DCOCOSDC=1 -DITTYP=128
$(MODDIR)/boot_sdc: boot_sdc.asm | $(MODDIR)
	$(AS) $(AFLAGS) $< $(ASOUT)$@ $(SDC_FLAGS) -DDNum=0

$(MODDIR)/llcocosdc.dr: llcocosdc.asm | $(MODDIR)
	$(AS) $(AFLAGS) $< $(ASOUT)$@ $(SDC_FLAGS)

$(MODDIR)/ddsd0_cocosdc.dd: superdesc.asm | $(MODDIR)
	$(AS) $(AFLAGS) $< $(ASOUT)$@ $(SDC_FLAGS) -DDD=1 $(ID0)

$(MODDIR)/sd0_cocosdc.dd: superdesc.asm | $(MODDIR)
	$(AS) $(AFLAGS) $< $(ASOUT)$@ $(SDC_FLAGS) $(ID0)

$(MODDIR)/sd1_cocosdc.dd: superdesc.asm | $(MODDIR)
	$(AS) $(AFLAGS) $< $(ASOUT)$@ $(SDC_FLAGS) $(ID1)
