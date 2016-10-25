Using Jetpack social menus can be an easy way to add a social menu to your theme. However, they currently only support icon fonts. 

To use SVG instead, you'll need to overwrite the markup a bit:

```
// Add theme support for Social Menus
add_theme_support( 'jetpack-social-menu' );

function justonetree_social_menu() {
	if ( ! function_exists( 'jetpack_social_menu' ) ) :
		return;
	else :
		if ( has_nav_menu( 'jetpack-social-menu' ) ) : ?>
			<nav class="jetpack-social-navigation" role="navigation">
				<?php
					wp_nav_menu( array(
						'theme_location'  => 'jetpack-social-menu',
						'link_before'     => '',
						'link_after'      => '',
						'depth'           => 1,
					) );
				?>
			</nav><!-- .jetpack-social-navigation -->
		<?php endif;
	endif;
}
```

Then, just be sure to hide elements you don't need with CSS:

```
/* Jetpack social menus */
.jetpack-social-navigation a::before {
  display: none !important;
}

.jetpack-social-navigation a {
		background: $color__primary;
		border-radius: 50%;
		display: inline-block;
		height: 40px !important;
		padding: 8px;
		width: 40px !important;

		svg {
			fill: $color__white;
			height: 24px;
			width: 24px;
		}
}
```