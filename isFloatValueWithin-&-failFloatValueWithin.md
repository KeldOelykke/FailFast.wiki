[FloatValueWithinTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueWithinTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueWithinFailNoMessage() {
		float valueA = 0.123f;
		float valueMin = 0.122f;
		float valueMax = 0.124f;
		try
		{
			if(checker.isFloatValueWithin(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueWithin(this, "valueA");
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
	public void testFloatValueWithinFailMessage() {
		float valueA = 0.123f;
		float valueMin = 0.124f;
		float valueMax = 0.122f;
		try
		{
			if(checker.isFloatValueWithin(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueWithin(this, "valueA", "Extra info goes here");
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
	public void testFloatValueWithinNoFail() {
		float valueA = 0.1241f;
		float valueMin = 0.123f;
		float valueMax = 0.124f;
		if(checker.isFloatValueWithin(this, valueA, valueMin, valueMax))
		{
			failer.failFloatValueWithin(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueWithinFailFloatMin() {
		float valueA = Float.MIN_VALUE;
		float valueMin = valueA;
		float valueMax = valueA;
		try
		{
			if(checker.isFloatValueWithin(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueWithin(this, "valueA");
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
	public void testFloatValueWithinFailFloatMax() {
		float valueA = Float.MAX_VALUE;
		float valueMin = valueA;
		float valueMax = valueA;
		try
		{
			if(checker.isFloatValueWithin(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueWithin(this, "valueA", "Extra info goes here");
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
	public void testFloatValueWithinFailMinusZeroVsZero() {
		float valueA = -0f;
		float valueMin = 0f;
		float valueMax = 0f;
		try
		{
			if(checker.isFloatValueWithin(this, valueA, valueMin, valueMax))
			{
				failer.failFloatValueWithin(this, "valueA", "Extra info goes here");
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

*FloatValueWithinTest.testFloatValueWithinFailMessage: float 'valueA'(0.123) is within float range [0.124;0.122]. Extra info goes here.*

*FloatValueWithinTest.testFloatValueWithinFailFloatMax: float 'valueA'(3.4028235E38) is within float range [3.4028235E38;3.4028235E38]. Extra info goes here.*

*FloatValueWithinTest.testFloatValueWithinFailFloatMin: float 'valueA'(1.4E-45) is within float range [1.4E-45;1.4E-45].*

*FloatValueWithinTest.testFloatValueWithinFailMinusZeroVsZero: float 'valueA'(-0.0) is within float range [0.0;0.0]. Extra info goes here.*

*FloatValueWithinTest.testFloatValueWithinFailNoMessage: float 'valueA'(0.123) is within float range [0.122;0.124].*