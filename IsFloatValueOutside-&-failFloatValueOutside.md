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
			System.out.println(failFastException.getMessage());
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
				failer.failFloatValueOutside(this, "valueA", "Extra info goes here");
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
			System.out.println(failFastException.getMessage());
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
				failer.failFloatValueOutside(this, "valueA", "Extra info goes here");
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
	public void testFloatValueOutsideFailMinusZeroVsZero() {
		float valueA = Float.intBitsToFloat(Float.floatToIntBits(0f) + 0x1);
		float valueMin = 0f;
		float valueMax = 0f;
		try
		{
			if(checker.isFloatValueOutside(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueOutside(this, "valueA", "Extra info goes here");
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

*FloatValueOutsideTest.testFloatValueOutsideFailMinusZeroVsZero: float 'valueA'(1.4E-45) is outside float range [0.0;0.0]. Extra info goes here.*

*FloatValueOutsideTest.testFloatValueOutsideFailFloatMax: float 'valueA'(3.4028235E38) is outside float range [1.4E-45;3.4028233E38]. Extra info goes here.*

*FloatValueOutsideTest.testFloatValueOutsideFailFloatMin: float 'valueA'(1.4E-45) is outside float range [2.8E-45;3.4028235E38].*

*FloatValueOutsideTest.testFloatValueOutsideFailMessage: float 'valueA'(0.122) is outside float range [0.124;0.123]. Extra info goes here.*

*FloatValueOutsideTest.testFloatValueOutsideFailNoMessage: float 'valueA'(0.121) is outside float range [0.122;0.123].*