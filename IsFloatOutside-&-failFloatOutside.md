[FloatOutsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatOutsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailNoMessage() {
		float valueA = 0.121f;
		float valueMin = 0.122f;
		float valueMax = 0.123f;
		try
		{
			if(checker.isFloatOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatOutside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailMessage() {
		float valueA = 0.122f;
		float valueMin = 0.124f;
		float valueMax = 0.123f;
		try
		{
			if(checker.isFloatOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatOutside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testComparableOutsideNoFail() {
		float valueA = 0.123f;
		float valueMin = 0.123f;
		float valueMax = 0.124f;
		if(checker.isFloatOutside(this, valueA, valueMin, valueMax))
		{
			failer.failFloatOutside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMin() {
		float valueA = Float.MIN_VALUE;
		float valueMin = Float.intBitsToFloat(Float.floatToIntBits(Float.MIN_VALUE) + 0x1);
		float valueMax = Float.MAX_VALUE;
		try
		{
			if(checker.isFloatOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatOutside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMax() {
		float valueA = Float.MAX_VALUE;
		float valueMin = Float.MIN_VALUE;
		float valueMax = Float.intBitsToFloat(Float.floatToIntBits(Float.MAX_VALUE) - 0x1);
		try
		{
			if(checker.isFloatOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatOutside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatOutsideFailMinusZeroVsZero() {
		float valueA = Float.intBitsToFloat(Float.floatToIntBits(0f) + 0x1);
		float valueMin = 0f;
		float valueMax = 0f;
		try
		{
			if(checker.isFloatOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatOutside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*FloatOutsideTest.testFloatOutsideFailMinusZeroVsZero: Float 'valueA'(1.4E-45) is outside Float range [0.0;0.0]. Extra info goes here.*

*FloatOutsideTest.testComparableOutsideFailMessage: Float 'valueA'(0.122) is outside Float range [0.124;0.123]. Extra info goes here.*

*FloatOutsideTest.testComparableOutsideFailComparableMax: Float 'valueA'(3.4028235E38) is outside Float range [1.4E-45;3.4028233E38]. Extra info goes here.*

*FloatOutsideTest.testComparableOutsideFailComparableMin: Float 'valueA'(1.4E-45) is outside Float range [2.8E-45;3.4028235E38].*

*FloatOutsideTest.testComparableOutsideFailNoMessage: Float 'valueA'(0.121) is outside Float range [0.122;0.123].*