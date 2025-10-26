CC=gcc
CFLAGS=-Wall -O2
LIBS=

all: split-userlog 

split-userlog: split-userlog.o
	$(CC) $(CFLAGS) -o split-userlog split-userlog.o $(LIBS)

split-userlog.o: split-userlog.c 
	$(CC) $(CFLAGS) -c -o split-userlog.o split-userlog.c

clean:
	rm -f split-userlog split-userlog.o

install: all
	mv split-userlog /usr/local/sbin
	chmod 755 /usr/local/sbin/split-userlog
	strip /usr/local/sbin/split-userlog



