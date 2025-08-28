pkgname=python-jinja2
pkgver=3.1.6
pkgrel=1
pkgdesc="A simple pythonic template language written in Python"
arch=('x86_64')
url="https://jinja.palletsprojects.com/en/3.1.x/"
license=('BSD-3-Clause')
depends=(
    'python'
    'python-markupsafe'
)
makedepends=(
    'python-build'
    'python-flit-core'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/pallets/jinja/releases/download/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(0137fb05990d35f1275a587e9aee6d56da821fc83491a0fb838183be43f66d6d)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
