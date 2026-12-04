# Maintainer: Yao Zi <ziyao@disroot.org>

pkgname=python-docutils
_pyname=${pkgname#*-}
pkgver=0.23.1
pkgrel=1
pkgdesc='An open-source text processing system for processing plaintext documentation into useful formats'
url='https://docutils.sourceforge.io/'
arch=(any)
license=(custom)
depends=(python)
optdepends=('python-pygments: for syntax highlighting')
makedepends=(python-build python-installer python-setuptools python-flit-core)
checkdepends=(python-pytest)
source=("https://files.pythonhosted.org/packages/source/d/docutils/docutils-$pkgver.tar.gz")
sha256sums=('8a83ac8810e41228b6f20e96a183abd2460a1757f78e2603e3d4b31fe7d29622')

build () {
	cd $_pyname-$pkgver
	python -m build --wheel --no-isolation --skip-dependency-check
}

# missing python-pillow
# check() {
#	cd $_pyname-$pkgver
#	pytest -v
# }

package() {
	cd $_pyname-$pkgver
	python -m installer --destdir "$pkgdir" dist/*.whl
	_install_license_ COPYING.rst
}
