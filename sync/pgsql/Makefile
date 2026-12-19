#
#  Synopsis:
#  	Ye old makefile
#
include ../../local.mk
include ../../blobio.mk

_MAKE=$(MAKE) $(MFLAGS)

MKMK=blobio-sync-pgsql.mkmk

COMPILEs := $(shell  (. ./$(MKMK) && echo $$COMPILEs))
SBINs := $(shell  (. ./$(MKMK) && echo $$SBINs))
SRCs := $(shell  (. ./$(MKMK) && echo $$SRCs))
LIBs := $(shell  (. ./$(MKMK) && echo $$LIBs))

all: $(COMPILEs)
clean:
	rm --force $(COMPILEs)

jaccard-tip: jaccard-tip.go
	$(GOEXE) build jaccard-tip.go
jaccard: jaccard.go
	$(GOEXE) build jaccard.go

install-dirs:
	cd .. && $(_MAKE) install-dirs

install: $(SBINs) $(LIBs)
	$(_MAKE) install-dirs

	install -g $(DIST_GROUP) -o $(DIST_USER) -m ug=r,o=		\
		$(LIBs)							\
		$(DIST_ROOT)/lib
	install -g $(DIST_GROUP) -o $(DIST_USER) -m u=rx,go=		\
		$(SBINs)						\
		$(DIST_ROOT)/sbin

dev-links dl:
	test -e etc || ln -s . etc
	test -e lib || ln -s . lib
	test -e run || ln -s . run
	test -e sbin || ln -s . sbin
	test -e log || ln -s . log
	test -e spool || ln -s . spool
	test -e append-xdr || ln -s ../append-xdr .
	test -e floq-log-Dow || ln -s ../floq-log-Dow .
clean-dev-links cl:
	rm --force etc lib run sbin log spool append-xdr floq-log-Dow

distclean:
	test ! -d $(DIST_ROOT)/lib || (cd $(DIST_ROOT)/lib;  rm -f $(LIBs))
	test ! -d $(DIST_ROOT)/sbin || (cd $(DIST_ROOT)/sbin;  rm -f $(SBINs))
	test ! -d $(DIST_ROOT)/src || (cd $(DIST_ROOT)/src && rm -f $(SRCs))
world:
	$(MAKE) $(MFLAGS) clean
	$(MAKE) $(MFLAGS) all
	$(MAKE) $(MFLAGS) distclean
	$(MAKE) $(MFLAGS) install
tar:
	make-make tar $(MKMK)

upsert-brr_blob_size: upsert-brr_blob_size.pgc
	ecpg upsert-brr_blob_size.pgc
	$(CC) $(CFLAGS) 						\
		-I$(JMSCOTT_INC)					\
		-I$(PGINC) 						\
		upsert-brr_blob_size.c					\
		-o upsert-brr_blob_size					\
		-L$(JMSCOTT_ROOT)/lib -ljmscott				\
		-L$(PGLIB) -lecpg
	rm upsert-brr_blob_size.c
upsert-brr_discover: upsert-brr_discover.pgc
	ecpg upsert-brr_discover.pgc
	$(CC) $(CFLAGS) 						\
		-I$(JMSCOTT_INC)					\
		-I$(PGINC) 						\
		upsert-brr_discover.c					\
		-o upsert-brr_discover					\
		-L$(JMSCOTT_ROOT)/lib -ljmscott				\
		-L$(PGLIB) -lecpg
	rm upsert-brr_discover.c

exists-brr_blob_size: exists-brr_blob_size.pgc
	ecpg exists-brr_blob_size.pgc
	$(CC) $(CFLAGS) 						\
		-I$(JMSCOTT_INC)					\
		-I$(PGINC) 						\
		exists-brr_blob_size.c					\
		-o exists-brr_blob_size					\
		-L$(JMSCOTT_ROOT)/lib -ljmscott				\
		-L$(PGLIB) -lecpg
	rm exists-brr_blob_size.c

exists-brr_discover: exists-brr_discover.pgc
	ecpg exists-brr_discover.pgc
	$(CC) $(CFLAGS) 						\
		-I$(JMSCOTT_INC)					\
		-I$(PGINC) 						\
		exists-brr_discover.c					\
		-o exists-brr_discover					\
		-L$(JMSCOTT_ROOT)/lib -ljmscott				\
		-L$(PGLIB) -lecpg
	rm exists-brr_discover.c

blobio.floq.example:							\
	main.floq							\
	common.floq							\
	brr.floq							\
	brr_blob_size.floq						\
	brr_discover.floq

	./make-blobio-floq >blobio.floq.example


