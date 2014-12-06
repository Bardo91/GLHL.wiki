1. [**Can't find driver libraries**](https://github.com/Bardo91/GLHL/wiki/Mali-Driver-Troubles#cant-find-driver-libraries-if-youve-got-this-kind-of-error)




***
### **Can't find driver libraries**: If you've got this kind of error.

	libGL error: MESA-LOADER: malformed or no PCI ID
	libGL error: dlopen /usr/lib/arm-linux-gnueabihf/dri/exynos_dri.so failed (/usr/lib/arm-linux-gnueabihf/dri/exynos_dri.so: cannot open shared object file: No such file or directory)
	libGL error: dlopen ${ORIGIN}/dri/exynos_dri.so failed (${ORIGIN}/dri/exynos_dri.so: cannot open shared object file: No such file or directory)
	libGL error: dlopen /usr/lib/dri/exynos_dri.so failed (/usr/lib/dri/exynos_dri.so: cannot open shared object file: No such file or directory)
	libGL error: unable to load driver: exynos_dri.so
	libGL error: driver pointer missing
	libGL error: failed to load driver: exynos

It means that you have some mess with [mesa](http://www.mesa3d.org/), odroid and mali drivers. To solve this follow this instructions: (Despite the error, everything goes right. The system point o this file, but it's not necessary, so think that erasing this reference should be enought to "solve" this message) 666 TODO