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

AC_PREREQ([2.69])
AC_INIT([libre-sapienza], [0.1], [andrea.monaco@autistici.org])
AC_CONFIG_SRCDIR([tax.h])
AC_CONFIG_HEADERS([config.h])

AM_INIT_AUTOMAKE

# prepare gettext
AM_GNU_GETTEXT([external])
AM_GNU_GETTEXT_VERSION(0.19)

# Checks for programs.
AC_PROG_CC

# Checks for libraries; first argument is the name of the library, second one
# is an example function to look for
AC_CHECK_LIB([curl], [curl_global_init])
AC_CHECK_LIB([jansson], [json_loads])
AC_CHECK_LIB([readline], [readline])

# Checks for header files.
AC_CHECK_HEADERS([locale.h stdlib.h string.h termios.h unistd.h])

# Checks for typedefs, structures, and compiler characteristics.
AC_TYPE_SIZE_T

# Checks for library functions.
AC_FUNC_MALLOC
AC_FUNC_REALLOC
AC_CHECK_FUNCS([setlocale strtol])

AC_CONFIG_FILES([Makefile po/Makefile.in])
AC_OUTPUT
