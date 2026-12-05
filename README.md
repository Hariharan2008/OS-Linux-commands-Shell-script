# OS-Linux-commands-Shell-scripting
Operating systems Lab exercise
# Linux commands-Shell scripting
Linux commands-Shell scripting

# AIM:
To practice Linux Commands and Shell Scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Execute the following commands

### Step 3:

Testing the commands for the desired output. 

# COMMANDS:
### Create the following files file1, file2 as follows:
cat > file1
```
chanchal singhvi
c.k. shukla
s.n. dasgupta
sumit chakrobarty
^d
```
cat > file2
```
anil aggarwal
barun sengupta
c.k. shukla
lalit chowdury
s.n. dasgupta
^d
```
### Display the content of the files
cat < file1
## OUTPUT


<img width="736" height="167" alt="680008069-b840098b-4676-4960-a27e-dbdbdb20ce64" src="https://github.com/user-attachments/assets/ccd99f03-6ebe-4c67-8090-27f20c080ba6" />



cat < file2
## OUTPUT


<img width="667" height="167" alt="680009936-5ef64d77-25a2-497a-b475-f8995d87d5a7" src="https://github.com/user-attachments/assets/e85c946b-2a19-4488-b230-a670c328f887" />



# Comparing Files
cmp file1 file2
## OUTPUT
 

<img width="587" height="68" alt="680010820-2c7b2154-18d8-44fc-9fd1-0dcb1c4ec386" src="https://github.com/user-attachments/assets/b513afa4-2cab-4d05-bfa0-948e4a51eabf" />



comm file1 file2
 ## OUTPUT


<img width="557" height="302" alt="680011976-9e75f00f-a6b0-4a12-9dc5-eb92ca682f32" src="https://github.com/user-attachments/assets/d0a0a72d-3489-4a0a-9973-41891ecc65a5" />


 
diff file1 file2
## OUTPUT


<img width="637" height="343" alt="680012639-9ac62575-2453-4f5d-a8ab-b36c856976dd" src="https://github.com/user-attachments/assets/8ed6c039-c7d5-4799-a85e-59d1aa99c9a6" />



#Filters

### Create the following files file11, file22 as follows:

cat > file11
```
Hello world
This is my world
^d
```
cat > file22
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
^d
```


cut -c1-3 file11
## OUTPUT


<img width="642" height="136" alt="680019475-7f36d78a-84c9-4688-919a-6f3a9c50f180" src="https://github.com/user-attachments/assets/31d6b7c6-9913-4c5d-89ed-c92640583b5e" />



cut -d "|" -f 1 file22
## OUTPUT


<img width="603" height="137" alt="680020697-42559aa3-6e6b-44f3-946f-1ddef02c1c7f" src="https://github.com/user-attachments/assets/826e8328-a459-4de5-90a9-b9e48ff6a04c" />



cut -d "|" -f 2 file22
## OUTPUT


cat < newfile 
```
Hello world
hello world
^d
````
cat > newfile 
Hello world
hello world
 
grep Hello newfile 
## OUTPUT

<img width="602" height="102" alt="680026285-0929cfe8-da3a-47f2-9dbb-f5cbea5803e5" src="https://github.com/user-attachments/assets/b9d2bf82-cbe8-4365-aae8-97a1bfbf5184" />



grep hello newfile 
## OUTPUT


<img width="557" height="75" alt="680032984-eb736d4b-46e5-44cb-99db-95a927903188" src="https://github.com/user-attachments/assets/c38f0e1c-6c36-4760-90f1-03d9a1e5d1a4" />




grep -v hello newfile 
## OUTPUT


<img width="558" height="70" alt="680033656-b7931f91-244a-47f7-8945-8663ae24aaec" src="https://github.com/user-attachments/assets/36ed52a1-e32f-49f6-a6d2-955a78868411" />



cat newfile | grep -i "hello"
## OUTPUT


<img width="712" height="103" alt="680034847-585c1aa4-0d4e-460a-8c12-f4704eea8669" src="https://github.com/user-attachments/assets/0e5891da-2cfa-49a6-a1d7-a8220a16cfcf" />




cat newfile | grep -i -c "hello"
## OUTPUT



<img width="736" height="75" alt="680036395-22266245-e830-4add-8061-d5a9843898ce" src="https://github.com/user-attachments/assets/f3c2cc32-f828-45df-894d-4da0036f17b4" />



grep -R ubuntu /etc
## OUTPUT


grep -w -n world newfile   
## OUTPUT




<img width="548" height="92" alt="680042691-3610667b-2a8b-459b-8c1a-859a9a446b2f" src="https://github.com/user-attachments/assets/047b49ae-a744-4db8-a668-52a16b3ee45f" />




cat < newfile 
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
```

cat > newfile
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
 ```
egrep -w 'Hello|hello' newfile 
## OUTPUT


<img width="612" height="92" alt="680045966-dde0ffa1-d60e-4228-a5a4-f6c876b920cd" src="https://github.com/user-attachments/assets/c4950703-dd35-48cc-bcd3-a09524c545db" />



egrep -w '(H|h)ello' newfile 
## OUTPUT


<img width="600" height="91" alt="680047035-19a7f263-4b78-4a3c-a280-5759a886f46c" src="https://github.com/user-attachments/assets/528ac4e8-e283-45ea-b580-93c6e2531042" />



egrep -w '(H|h)ell[a-z]' newfile 
## OUTPUT


<img width="642" height="92" alt="680049236-94ca021a-d414-413d-8ea8-af055f56a902" src="https://github.com/user-attachments/assets/e0dade90-c8ca-424f-ace4-763c18390156" />



egrep '(^hello)' newfile 
## OUTPUT


<img width="521" height="65" alt="680050382-476f019e-1156-4fc1-b009-153ea475c752" src="https://github.com/user-attachments/assets/e9394fe0-26a3-4efa-a00b-47d3dc51425c" />



egrep '(world$)' newfile 
## OUTPUT


<img width="542" height="125" alt="680051021-07596bb1-72a7-4599-b413-dfa586d9ebd9" src="https://github.com/user-attachments/assets/56916bd3-11e4-47ed-9c26-481a315e19f6" />



egrep '(World$)' newfile 
## OUTPUT


<img width="616" height="122" alt="680053603-71bfe0fb-e359-4738-a945-706b4841291d" src="https://github.com/user-attachments/assets/67503749-f472-4c6b-b5e0-d1842fc07db5" />



egrep '((W|w)orld$)' newfile 
## OUTPUT


<img width="616" height="122" alt="680053603-71bfe0fb-e359-4738-a945-706b4841291d" src="https://github.com/user-attachments/assets/8f7c6449-339a-43b2-a172-e2a7c80ebab0" />



egrep '[1-9]' newfile 
## OUTPUT


<img width="501" height="58" alt="680054121-95e895bf-e853-4311-8d02-0f68d3c94614" src="https://github.com/user-attachments/assets/c27e5949-cf98-4992-9229-32fd38681dd1" />



egrep 'Linux.*world' newfile 
## OUTPUT


<img width="587" height="90" alt="680055500-051e0e1a-8b8b-4314-9da5-36de631a7b04" src="https://github.com/user-attachments/assets/b0150d5a-4036-4ff3-82b2-95bedd0945be" />



egrep 'Linux.*World' newfile 
## OUTPUT


egrep l{2} newfile
## OUTPUT



egrep 's{1,2}' newfile
## OUTPUT 


<img width="561" height="120" alt="680058037-85f04219-5df2-4629-b52d-30786868965a" src="https://github.com/user-attachments/assets/5445aa92-a0f2-4010-a3b2-421b5910526a" />


cat > file23
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
1003 | Joe |  7000 | Developer
1001 | Ram | 10000 | HR
^d
```


sed -n -e '3p' file23
## OUTPUT


<img width="490" height="67" alt="680063807-3f983a7c-d7ee-46e8-a74e-48d4a5c2969c" src="https://github.com/user-attachments/assets/f76f6c57-b0c6-4e78-a9ba-ce657140dc31" />


sed -n -e '$p' file23
## OUTPUT


<img width="503" height="55" alt="680064598-05bd42ab-ec1a-4562-b214-0bf7d45703f2" src="https://github.com/user-attachments/assets/4b0f4f73-6bcf-4a89-8abe-f144c4dc77ee" />



sed  -e 's/Ram/Sita/' file23
## OUTPUT


<img width="576" height="271" alt="680065235-b72ca526-65b8-4f82-8492-b360a6668a58" src="https://github.com/user-attachments/assets/5423b0ea-8784-45b0-9caa-5bdfc5750e1c" />



sed  -e '2s/Ram/Sita/' file23
## OUTPUT


<img width="611" height="273" alt="680065768-d2ddf603-03ad-426a-abbe-32c3e4124f9b" src="https://github.com/user-attachments/assets/ffec718f-26e1-411a-9690-acde000b5ad2" />



sed  '/tom/s/5000/6000/' file23
## OUTPUT



<img width="611" height="263" alt="680066404-34608f01-1f84-412a-85f3-594ba8c50795" src="https://github.com/user-attachments/assets/b0348ea4-c644-46dd-8c4f-ef9eb59a6d75" />



sed -n -e '1,5p' file23
## OUTPUT


<img width="606" height="182" alt="680067101-8af6759b-0b33-4935-9f4a-7dc5eb021b43" src="https://github.com/user-attachments/assets/bb1d6f79-c20a-43e3-95ff-6881d2e5c492" />



sed -n -e '2,/Joe/p' file23
## OUTPUT



<img width="570" height="122" alt="680067883-de1d05d8-84db-457d-9a07-f601458eca13" src="https://github.com/user-attachments/assets/a3fcf75e-4656-450b-b6ec-b8cb11ee37b6" />



sed -n -e '/tom/,/Joe/p' file23
## OUTPUT


<img width="570" height="122" alt="680067883-de1d05d8-84db-457d-9a07-f601458eca13" src="https://github.com/user-attachments/assets/e8e67a16-10f9-42e6-9609-4246c98559dd" />



seq 10 
## OUTPUT


<img width="660" height="92" alt="680068575-231c80b1-748b-479c-b08f-d813a7850848" src="https://github.com/user-attachments/assets/503d0e81-37be-4e74-8e4a-e51b877aeda9" />



seq 10 | sed -n '4,6p'
## OUTPUT


<img width="441" height="332" alt="680068939-ccee1b23-e36b-440e-8dc5-20cf9e30cf8e" src="https://github.com/user-attachments/assets/eaec86f4-3c12-46ca-a061-0f7fafb334dd" />




seq 10 | sed -n '2,~4p'
## OUTPUT


<img width="540" height="120" alt="680069518-57460df7-cae0-4c27-b2e2-90d2a9206de7" src="https://github.com/user-attachments/assets/a7499e9d-de7c-4c72-b2ed-9d4db1d7ab82" />



seq 3 | sed '2a hello'
## OUTPUT


<img width="500" height="152" alt="680072248-6b9623c5-b952-44ac-b6a7-e7796d8a0d01" src="https://github.com/user-attachments/assets/5f73868a-455d-4309-a8db-b5d9c35d99c3" />



seq 2 | sed '2i hello'
## OUTPUT



<img width="511" height="127" alt="680072673-5529a5e1-1df9-4902-864e-503c7e4dae74" src="https://github.com/user-attachments/assets/87d00843-2060-479f-b850-b4b54b6b76d6" />



seq 10 | sed '2,9c hello'
## OUTPUT


<img width="545" height="122" alt="680073405-e745cd24-7354-4753-bbc5-04cb17ee6daa" src="https://github.com/user-attachments/assets/482ede3e-282a-4bbb-815a-6827605a749c" />



sed -n '2,4{s/^/$/;p}' file23
## OUTPUT


<img width="665" height="123" alt="680074403-88d84292-d44c-4082-a19d-1f4adce897e9" src="https://github.com/user-attachments/assets/f3cc900b-96a3-4f6f-a900-fa3c5f9b823a" />



sed -n '2,4{s/$/*/;p}' file23



<img width="618" height="126" alt="680075259-36e2260d-d756-4cbb-8bcc-cb5e6619877b" src="https://github.com/user-attachments/assets/809311f1-9962-4ab0-990c-bf2853bf8e27" />



#Sorting File content
cat > file21
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
sort file21
## OUTPUT


<img width="535" height="187" alt="680077130-a079339a-bd1f-4e64-92c0-c5d511bfbebf" src="https://github.com/user-attachments/assets/d06e73bd-f440-4957-aaa6-bf5a5aa68e1d" />


cat > file22
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
uniq file22
## OUTPUT


<img width="527" height="182" alt="680080114-4cee3503-ba24-4305-89a9-023b6be18a5d" src="https://github.com/user-attachments/assets/68fc5d56-f43d-4279-9378-06641620111a" />



#Using tr command

cat file23 | tr [:lower:] [:upper:]
 ## OUTPUT


<img width="623" height="225" alt="680304003-a69910e0-cac7-4abf-bfb4-b481d2a7934e" src="https://github.com/user-attachments/assets/f2afeab7-05a4-43d6-ad41-00a0bfb4a452" />



cat < urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
^d
 ```
cat > urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
 ```
cat urllist.txt | tr -d ' '
 ## OUTPUT


<img width="537" height="102" alt="680306669-7ccb7c81-76ad-4580-ac93-32efa18d4c43" src="https://github.com/user-attachments/assets/618fc951-c9f9-49a8-b228-327da9d3960d" />


 
cat urllist.txt | tr -d ' ' | tr -s '.'
## OUTPUT


<img width="696" height="102" alt="680307528-d88face8-2918-4758-8e60-0d3531508810" src="https://github.com/user-attachments/assets/cd8a885d-c931-4195-bea1-65e3a3315568" />





#Backup commands
tar -cvf backup.tar *
## OUTPUT



<img width="575" height="322" alt="680315559-cba9696b-ad7d-44a7-9539-2fb8ea04034a" src="https://github.com/user-attachments/assets/7e7323c2-47e4-4101-89bd-5d87e221e97c" />


mkdir backupdir
 
mv backup.tar backupdir

cd backupdir
 
tar -tvf backup.tar
## OUTPUT


<img width="792" height="393" alt="680316901-5f1e6029-7231-4f17-94bf-ff3437d961af" src="https://github.com/user-attachments/assets/09e72585-81cd-48ca-bc9b-4a1eefed47a3" />




tar -xvf backup.tar
## OUTPUT


<img width="592" height="322" alt="680317542-fe315e92-9330-45bd-9fd3-3e0d367ada96" src="https://github.com/user-attachments/assets/232e4a6c-e930-48de-93d0-cb58f724d222" />



gzip backup.tar

ls .gz
## OUTPUT
 

gunzip backup.tar.gz
## OUTPUT

 
# Shell Script
```
echo '#!/bin/sh' > my-script.sh
echo 'echo Hello World‘; exit 0 >> my-script.sh
```
chmod 755 my-script.sh
./my-script.sh
## OUTPUT

 

<img width="798" height="120" alt="680327194-d0d75f19-1025-4f13-999b-98361d3d979b" src="https://github.com/user-attachments/assets/f26f1d31-6206-43ce-9951-d7ff79290288" />



cat << stop > herecheck.txt
```
hello in this world
i cant stop
for this non stop movement
stop
```

cat herecheck.txt
## OUTPUT


<img width="502" height="97" alt="680328761-bfb20816-56ee-435d-850a-81625af87fa5" src="https://github.com/user-attachments/assets/3673cbfc-5221-4694-ac02-60e52c70e03a" />


cat < scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $1#
echo 'The $$ is ' $$
ps
^d
 ```

cat scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $\#
echo 'The $$ is ' $$
ps
```
 
chmod 777 scriptest.sh
 
./scriptest.sh 1 2 3

## OUTPUT

 

<img width="901" height="710" alt="680338496-311e0d8b-8578-4bd8-8e7e-681770340d9f" src="https://github.com/user-attachments/assets/298e7c8f-70af-456b-88ac-fb4f8d42899e" />



ls file1
## OUTPUT


<img width="480" height="77" alt="680339500-24b7a042-49f7-42ef-8aa1-193bff56a86c" src="https://github.com/user-attachments/assets/a2ed2644-db9e-46c0-b82d-aa923e62097e" />



echo $?
## OUTPUT 
./one
bash: ./one: Permission denied
 
echo $?
## OUTPUT 
 


<img width="613" height="247" alt="680341678-2a5b6386-00d1-4105-b1ad-e71a4f17ec77" src="https://github.com/user-attachments/assets/15404e5f-7693-4588-b208-ef05b264eed8" />



abcd
 
echo $?
 ## OUTPUT



<img width="483" height="122" alt="680342241-a837dc55-0ac4-4cba-ab6d-7872e7be9459" src="https://github.com/user-attachments/assets/826ceb6a-bd93-4cd1-b524-227cf6458795" />

 
# mis-using string comparisons

cat < strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
^d
```

cat strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
```
##OUTPUT




<img width="570" height="250" alt="680355578-1de94846-bd8a-4a7c-a069-95acbfa7de66" src="https://github.com/user-attachments/assets/6178bcc8-b349-479c-8efb-6aeaae69b3e7" />




chmod 755 strcomp.sh
 
./strcomp.sh 
## OUTPUT


<img width="697" height="128" alt="680356916-81caf327-1a69-4b8e-8a7d-dec4573fd3bb" src="https://github.com/user-attachments/assets/28e345d1-5ec0-4107-bf1a-f2c0e9b9eafc" />



# check file ownership
cat < psswdperm.sh 
```bash
\#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
^d
```

cat psswdperm.sh 
```bash
/#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
 ```
./psswdperm.sh
## OUTPUT


<img width="700" height="25" alt="680363517-7d6b27ca-24ba-4d21-bd1f-ac45b7966525" src="https://github.com/user-attachments/assets/7bdc8206-c474-4a62-bc82-29d52e8b7753" />



# check if with file location
cat>ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```
cat ifnested.sh 
```
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

./ifnested.sh 
## OUTPUT






# using numeric test comparisons
cat > iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
^d
```


cat iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
```

$ chmod 755 iftest.sh
 
$ ./iftest.sh 
##OUTPUT

# check if a file
cat > ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```

cat ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

$ chmod 755 ifnested.sh
 
$ ./ifnested.sh 
##OUTPUT

# looking for a possible value using elif
cat elifcheck.sh 
```bash
\#!/bin/bash
if [ $USER = Ram ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Rahim ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Robert ]
then
echo "Special testing account"
elif [ $USER = gganesh ]
then
echo "$USER, Do not forget to logout when you're done"
else
echo "Sorry, you are not allowed here"
fi
```

$ chmod 755 elifcheck.sh
 
$ ./elifcheck.sh 
## OUTPUT


# testing compound comparisons
cat> ifcompound.sh 
```bash
\#!/bin/bash
if [ -d $HOME ] && [ -w $HOME ]
then
echo "The file exists and you can write to it"
else
echo "I cannot write to the file"
fi
```
$ chmod 755 ifcompound.sh
$ ./ifcompound.sh 
## OUTPUT


<img width="707" height="94" alt="79" src="https://github.com/user-attachments/assets/e07806fb-0daf-4a7e-b310-4958cf43574e" />



# using the case command
cat >casecheck.sh 
```bash
case $USER in
Ram | Robert)
echo "Welcome, $USER"
echo "Please enjoy your visit";;
Rahim)
echo "Special testing account";;
gganesh)
echo "$USER, Do not forget to log off when you're done";;
*)
echo "Sorry, you are not allowed here";;
esac
```
$ chmod 755 casecheck.sh 
 
$ ./casecheck.sh 


<img width="670" height="79" alt="80" src="https://github.com/user-attachments/assets/83ddf982-273b-4efd-bdde-a65f1a6ac6f4" />


 
cat > whiletest
```bash
#!/bin/bash
#while command test
var1=10
while [ $var1 -gt 0 ]
do
echo $var1
var1=$[ $var1 - 1 ]
done
```
$ chmod 755 whiletest.sh
 
$ ./whiletest.sh
 


<img width="802" height="312" alt="81" src="https://github.com/user-attachments/assets/3361581a-d9da-4dd9-ad52-c4f4b64f256b" />


 
cat untiltest.sh 
```bash
\#using the until command
var1=100
until [ $var1 -eq 0 ]
do
echo $var1
var1=$[ $var1 - 25 ]
done
``` 
$ chmod 755 untiltest.sh
 

<img width="777" height="220" alt="82" src="https://github.com/user-attachments/assets/be073323-665a-467a-91b1-55f250a5b551" />


 
 
cat forin1.sh 
```bash
\#!/bin/bash
\#basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
 ```
 
$ chmod 755 forin1.sh
 
 
<img width="786" height="246" alt="83" src="https://github.com/user-attachments/assets/6ff40984-149e-4074-95f9-5f728616a807" />



cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
 ```
 
$ chmod 755 forin2.sh
 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
```
$ chmod 755 forin2.sh
 
$ ./forin2.sh 


<img width="661" height="186" alt="85" src="https://github.com/user-attachments/assets/50a88717-fe43-4606-8649-8e22b0127cd3" />


 
cat forin3.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don\'t know if "this'll" work
do
echo "word:$test"
done
```
$ ./forin3.sh 
 
cat forin1.sh 
```bash
#!/bin/bash
# basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
```
$ chmod 755 forin1.sh

## OUTPUT



<img width="707" height="205" alt="107" src="https://github.com/user-attachments/assets/0ef22341-cc38-49e5-811d-ac92134c69e9" />



cat forinfile.sh 
```bash
#!/bin/bash
# reading values from a file
file="cities"
for state in `cat $file`
do
echo "Visit beautiful $file“
done
```
$ chmod 777 forinfile.sh
$ cat cities
Hyderabad
Alampur
Basara
Warangal
Adilabad
Bhadrachalam
Khammam

## OUTPUT


<img width="737" height="454" alt="86" src="https://github.com/user-attachments/assets/5be2ee67-7693-48ca-8ae6-78dd9130c8cc" />




cat forctype.sh 
```bash
#!/bin/bash
# testing the C-style for loop
for (( i=1; i <= 5; i++ ))
do
echo "The value of i is $i"
done
````
$ chmod 755 forctype.sh
$ ./forctype.sh 
## OUTPUT


<img width="751" height="172" alt="88" src="https://github.com/user-attachments/assets/7a1abbe9-fc58-42a4-8e8e-13d9a05f8b0a" />



cat forctype1.sh 
```bash
#!/bin/bash
# multiple variables
for (( a=1, b=5; a <= 5; a++, b-- ))
do
echo "$a - $b"
done
```
$ chmod 755 forctype.sh
$ ./forctype1.sh 
## OUTPUT

<img width="782" height="355" alt="89" src="https://github.com/user-attachments/assets/5b90b63d-b53a-4b00-91f5-bd5b74624af4" />



cat fornested1.sh 
```bash
#!/bin/bash
# nesting for loops
for (( a = 1; a <= 3; a++ ))
do
echo "Starting loop $a:"
for (( b = 1; b <= 3; b++ ))
do
echo " Inside loop: $b"
done
done
```
$ chmod 755 fornested1.sh
 
$ ./fornested1.sh 
 ## OUTPUT

 
<img width="782" height="355" alt="89" src="https://github.com/user-attachments/assets/6b758615-0e52-4378-b839-d96e27c09259" />



cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
break
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```
## OUTPUT

<img width="746" height="127" alt="92" src="https://github.com/user-attachments/assets/547bb0a2-a38a-4813-908f-4ea7092cb53a" />



$ chmod 755 forbreak.sh
 
$ ./forbreak.sh 
 
cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
continue
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```

 
$ chmod 755 forcontinue.sh
 
$ ./forcontinue.sh 
## OUTPUT
 

<img width="766" height="178" alt="93" src="https://github.com/user-attachments/assets/54a4868d-ce9f-44b2-942d-74b572bb7abc" />




cat exread.sh 
```bash
#!/bin/bash
# testing the read command
echo -n "Enter your name: "
read name
echo "Hello $name, welcome to my program. "
 ```
 
$ chmod 755 exread.sh 
 
$ ./exread.sh 
## OUTPUT


<img width="2168" height="725" alt="381aa7f4-78e0-4990-83f0-afdceddf6380" src="https://github.com/user-attachments/assets/b54e3504-a4cf-46f5-80e1-1eb4f2d6f7ac" />



 cat exread1.sh
```bash
#!/bin/bash
# testing the read command
read -p "Enter your name: " name
echo "Hello $name, welcome to my program. “
``` 
$ chmod 755 exread1.sh 

## OUTPUT


<img width="697" height="111" alt="95" src="https://github.com/user-attachments/assets/4cfeeeec-948a-4e55-8ace-828c97b89b3e" />



$ ./exread1.sh 
 
cat funcex.sh
```bash
#!/bin/bash
# trying to access script parameters inside a function
function func {
echo $[ $1 * $2 ]
}
if [ $# -eq 2 ]
then
value=`func $1 $2`
echo "The result is $value"
else
echo "Usage: badtest1 a b"
fi
```
## OUTPUT
 ./funcex.sh 


<img width="727" height="81" alt="96" src="https://github.com/user-attachments/assets/bbb9db9d-2caa-4a81-9dca-0248b29bafab" />

 
 ./funcex.sh 1 2

 

<img width="722" height="85" alt="97" src="https://github.com/user-attachments/assets/8d784358-5997-4cbe-ad55-8f9f0c5453c4" />



cat argshift.sh
```bash
#!/bin/bash 
 while (( "$#" )); do 
  echo $1 
  shift 
done
```
$ chmod 777 argshift.sh

## OUTPUT
$ ./argshift.sh 1 2 3



<img width="809" height="132" alt="98" src="https://github.com/user-attachments/assets/2e7b5cc3-e062-4e7d-9679-e1a36fe4ef54" />


 
 cat argshift1.sh
```bash
 #/bin/bash 
 # store arguments in a special array 
args=("$@") 
# get number of elements 
ELEMENTS=${#args[@]} 
 # echo each element in array  
# for loop 
for (( i=0;i<$ELEMENTS;i++)); do 
    echo ${args[${i}]} 
done
```
$ chmod 777 argshift.sh
## OUTPUT
$ ./argshift.sh 1 2 3



<img width="809" height="132" alt="98" src="https://github.com/user-attachments/assets/9304b2da-90e6-48c0-81fa-731b592331bf" />


 
cat argshift.sh
```bash
#!/bin/bash 
set -x 
while (( "$#" )); do 
  echo $1 
  shift 
done
set +x
```
## OUTPUT
 ./argshift.sh 1 2 3
 



<img width="756" height="404" alt="99" src="https://github.com/user-attachments/assets/9e3e33a0-aff4-4176-b86f-cac94ca7ff13" />


 
cat > nc.awk
```bash
BEGIN{}
{
print len=length($0),"\t",$0 
wordcount+=NF
chrcnt+=len
}
END {
print "total characters",chrcnt 
print "Number of Lines are",NR
print "No of Words count:",wordcount
}
 ```
cat>data.dat
```bash
bcdfghj
abcdfghj
bcdfghj
ebcdfghj
bcdfghj
ibcdfghj
bcdfghj
obcdfghj
bcdfghj
ubcdfghj
```
awk -f nc.awk data.dat
## OUTPUT 
 



<img width="707" height="380" alt="105" src="https://github.com/user-attachments/assets/f03a9eb6-dce7-406e-bb66-ef7d710ba886" />




cat > palindrome.sh
```bash
#num=545
echo "Enter the number"
read num
s=0
rev=""
temp=$num
while [ $num -gt 0 ]
do
	# Get Remainder
	s=$(( $num % 10 ))
	# Get next digit
	num=$(( $num / 10 ))
	# Store previous number and
	# current digit in reverse
	rev=$( echo ${rev}${s} )
done
if [ $temp -eq $rev ];
then
	echo "Number is palindrome"
else
	echo "Number is NOT palindrome"
fi
```
## OUTPUT 



<img width="730" height="135" alt="106" src="https://github.com/user-attachments/assets/c75f5ce3-f38e-472d-a6a4-2fa2752b39e1" />



# RESULT:
The Commands are executed successfully.
