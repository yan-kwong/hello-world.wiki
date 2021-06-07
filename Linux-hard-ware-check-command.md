No.		command
1	Hareware all info	  /usr/platform/`uname -m`/sbin/prtdiag -v
2	hareware  info	某些机器可以到/usr/sbin下运行 prtconf
3	cpu info	 kstat -m cpu_info
4	system info	uname -a或uname -X
5	ip&mac	/usr/bin/netstat -pn |grep SP
6	OS	cat /etc/release
7	get numbers of CPU	/usr/sbin/psrinfo -p
8	System  Product Name	/usr/sbin/prtconf -b
		metadb
		metastat -t
		cfgadm -al
		cgg  fgadm -a  c -c uncfonig       onfigure c0::dsk/c0t0d0
		metadetach -f
		metastat -pdetet -h
		metadetach -f d10  0 d10
		metaclear -r
		cfgadm -ak  al 
		prtvtoc 
		fmthard -s 
