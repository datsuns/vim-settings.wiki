```dockerfile
#----------------------------------
# 669MB
FROM ubuntu:22.04 AS setup

RUN     apt update && apt install -y sudo git gcc make libncursesw5-dev

#RUN     git clone https://github.com/vim/vim.git /tmp/vim
COPY    resource/vim  /tmp/vim

WORKDIR /tmp/vim
RUN     ./configure
RUN     make -j 8
RUN     make install

#----------------------------------
# 130MB
FROM ubuntu:22.04 AS environment

# vim
COPY --from=0 /usr/local/bin/ex           /usr/local/bin/
COPY --from=0 /usr/local/bin/rview        /usr/local/bin/
COPY --from=0 /usr/local/bin/rvim         /usr/local/bin/
COPY --from=0 /usr/local/bin/view         /usr/local/bin/
COPY --from=0 /usr/local/bin/vim          /usr/local/bin/
COPY --from=0 /usr/local/bin/vimdiff      /usr/local/bin/
COPY --from=0 /usr/local/bin/vimtutor     /usr/local/bin/
COPY --from=0 /usr/local/bin/xxd          /usr/local/bin/
COPY --from=0 /usr/local/share/vim        /usr/local/share/vim
COPY --from=0 /usr/local/share/man/man1/* /usr/local/share/man/man1/
COPY --from=0 /usr/local/share/man/ja/*   /usr/local/share/man/ja/

CMD echo 'Hello docker world!2'
```