# Copyright (C) 2020 Andrea G. Monaco
# 
# This file is part of libre-sapienza.
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <https://www.gnu.org/licenses/>.
#

SUBDIRS = po

AM_CFLAGS = -O0 -g -Wall -DLOCALEDIR='"$(localedir)"'

bin_PROGRAMS = libre-sapienza
libre_sapienza_SOURCES = student.c student.h exam.c exam.h input.c input.h tax.c tax.h main.c main.h network.c network.h util.c util.h

ACLOCAL_AMFLAGS = -I m4

EXTRA_DIST = config.rpath m4/ChangeLog
