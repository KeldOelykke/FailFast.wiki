[FloatValueOutsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueOutsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueOutsideFailNoMessage() {
		float valueA = 0.121f;
		float valueMin = 0.122f;
		float valueMax = 0.123f;
		try
		{
			if(checker.isFloatValueOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueOutside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueOutsideFailMessage() {
		float valueA = 0.122f;
		float valueMin = 0.124f;
		float valueMax = 0.123f;
		try
		{
			if(checker.isFloatValueOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueOutside(this, "valueA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testFloatValueOutsideNoFail() {
		float valueA = 0.123f;
		float valueMin = 0.123f;
		float valueMax = 0.124f;
		if(checker.isFloatValueOutside(this, valueA, valueMin, valueMax))
		{
			failer.failFloatValueOutside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	@Test(expected=FailFastException.class)
	public void testFloatValueOutsideFailValuesAndNoMessage() {
		float valueA = 0.124f;
		float valueMin = -valueA;
		float valueMax = 0.123f;
		try
		{
			if(checker.isFloatValueOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueOutside(this, "valueA", valueMin, valueMax);
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueOutsideFailValuesAndMessage() {
		float valueA = -0.124f;
		float valueMin = -0.123f;
		float valueMax = 0.123f;
		try
		{
			if(checker.isFloatValueOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueOutside(this, "valueA", valueMin, valueMax, "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueOutsideFailFloatMin() {
		float valueA = Float.MIN_VALUE;
		float valueMin = Float.intBitsToFloat(Float.floatToIntBits(Float.MIN_VALUE) + 0x1);
		float valueMax = Float.MAX_VALUE;
		try
		{
			if(checker.isFloatValueOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueOutside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueOutsideFailFloatMax() {
		float valueA = Float.MAX_VALUE;
		float valueMin = Float.MIN_VALUE;
		float valueMax = Float.intBitsToFloat(Float.floatToIntBits(Float.MAX_VALUE) - 0x1);
		try
		{
			if(checker.isFloatValueOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueOutside(this, "valueA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueOutsideFailMinusZeroVsZero() {
		float valueA = Float.intBitsToFloat(Float.floatToIntBits(0f) + 0x1);
		float valueMin = 0f;
		float valueMax = 0f;
		try
		{
			if(checker.isFloatValueOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueOutside(this, "valueA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}